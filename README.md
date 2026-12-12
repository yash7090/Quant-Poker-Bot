The Poker Bot

A quantitative poker agent that uses exact probability calculation and expected value analysis to play a three-card poker variant.

Project Overview

This is a poker bot designed to operate in a game of incomplete information. The goal was to build an agent that makes decisions from probabilities and expected value rather than intuition. The bot computes its exact chance of winning each hand, compares it against thresholds derived from the game's payoffs, and adjusts to how its opponent plays, choosing an action (Fold, Call, Raise) in real time.

TABLE OF CONTENTS

•Features

•Technical Methodology

•Installation & Usage

•Code Structure


FEATURES

•Exact Probability Engine: Enumerates every possible opponent hand to calculate the exact win probability.

•Expected Value (EV) Analysis: The call and raise thresholds are derived from the game's payoff table.

•Complete Hand Evaluation: Ranks all three-card hands and handles tie-breakers, including edge cases like the low straight (A-2-3) against higher straights.

•Opponent Profiling: Adjusts strategy based on the opponent's observed fold, call and raise rates.

•Risk Management: Changes how tightly it plays in the final rounds depending on the score (protecting a lead or taking more risk when behind).


TECHNICAL METHODOLOGY

The bot's decision-making is divided into three core components:

1. The Quant Engine (Probability Calculation)

•Problem: Poker is a game of incomplete information; the opponent's cards are unknown.

•Solution: The bot knows its two hole cards and the table card, leaving 49 unknown cards. It generates every possible opponent hand, all C(49, 2) = 1,176 of them, using itertools.combinations, and compares each against its own hand. Hands are ranked as straight flush > three of a kind > straight > flush > pair > high card, with tie-breakers within each category. A tie counts as half a win.

•Why enumeration: The space of opponent hands is small enough to check completely, so the win probability is exact rather than a sampled estimate. With more unknown cards or more opponents, random sampling (Monte Carlo) would be needed instead.

2. The Economist (Expected Value & Thresholds)

•Core Concept: The bot plays based on Expected Value (EV), not feelings.

•Model: The opponent is assumed to stay in the hand. A showdown after calling wins or loses 2 points, a showdown after raising wins or loses 3 points, and folding loses 1 point.

•Call vs. Fold: EV(Call) = 2p - 2(1 - p) = 4p - 2, and EV(Fold) = -1. Calling is better when 4p - 2 > -1, that is, when the win probability p is above 25%. The bot calls above 26%, a small safety margin.

•Raise vs. Call: EV(Raise) = 3p - 3(1 - p) = 6p - 3. Raising beats calling when 6p - 3 > 4p - 2, that is, when p is above 50%. Raising at close to 50% is close to a coin flip with higher stakes, so the bot adds a 10% safety margin and raises only above 60%.

•Randomization: A small random offset (±0.01) is added to the thresholds so the bot's play is harder to predict.

3. The Strategist (Opponent Profiling & Risk Management)

•Profiling: After the opponent has made more than 20 actions, the bot categorizes them from their action rates:

  •Calling Station (calls more than 20% of the time): no bluffing, since they rarely fold.
  
  •Scared Player (folds more than 50% of the time): the bot raises more often and occasionally raises with a 40–50% hand (semi-bluff).
  
  •Maniac (raises more than 40% of the time): the bot tightens both thresholds and occasionally just calls with a very strong hand (above 92%) to keep the opponent betting.
  

•Dynamic Adjustment: The bot assumes a match of about 1,000 rounds and treats the point where the opponent has made more than 950 actions as the final stretch. There it adjusts to the score: it plays tighter when ahead by more than 40 points to protect the lead, and looser when behind by more than 20 points to take more risk.

INSTALLATION & USAGE

Prerequisites

•Python 3.x

•Standard library only: json, sys, itertools, random

Running the Project

1. Clone the repository:

```bash
git clone https://github.com/yash7090/Quant-Poker-Bot.git
cd Quant-Poker-Bot
```

2. Run the main script with a game state:

Example:

```bash
echo '{"your_hole": ["AS", "KD"], "table_card": "7H", "opponent_stats": {"fold": 3, "call": 5, "raise": 2}, "your_points": 10, "opponent_points": 4}' | python3 player.py
```

Output:
```bash
{"action": "RAISE"}
```

3. The script reads the game state from stdin (standard input) as a JSON object and writes the chosen action (FOLD, CALL or RAISE) to stdout (standard output) as a JSON object. If the input is missing or invalid, it folds.
   

CODE STRUCTURE 

The bot was built on the competition's player template, which handles input and output. The strategy is in decide_action.

•player.py: Main script containing all logic:

  •parse_card, is_straight_3, hand_category: card parsing and hand ranking
  
  •decide_action: probability calculation, thresholds, opponent profiling and end-game adjustments
  
  •main: reads the game state and writes the action



