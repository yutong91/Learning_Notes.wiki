#Content#
1. [Game Theory](#game-theory)
2. [Dominant Strategy](#dominant-strategy)
3. [Nash Equilibrium](#nash-equilibrium)

#Notes#
###Game Theory###
* **Definition**: Game Theory model situation in which multiple participants interact or affect each other's outcomes.
* **Elements**: A game consists of three things:
  - A set of players
  - Each player has set of options how to behave called strategies
  - For each choice of strategies, each player receives a payoff from the game.
* **Formulation**:
  - The players are indexed by i from 1 to n;
  - Let Si denote the set of strategies available to player i and let si {in} Si denote an arbitrary member of this set ---> (s1, ..., sn) denotes a combination of strategies
  - Let ui(s1, ..., sn) be the payoff to player i if the players choose the strategies
  - a n-player game is specified by the players' strategy space and utility functions (s1, ..., sn)
_G = {S1,..., Sn;u1,...un}_

####Dominant Strategy####
* **Best response**: S is a best response to T if P1(S,T) >= P1(S',T) for all other strategies S' of player 1. S strict best response when P1(S,T) > P1(S',T).
* **Dominant Strategy**: A dominant strategy is a best response to every strategy of the other player.
* Do not need to consider others' strategies, only this player
* ui(s1,...,si-1,s',si+1,...sn) > ui(s1,...,si-1,s'',si+1,...sn)

####Nash Equilibrium####
* **Definition**: For strategy S by player 1 and T by player 2, the pair (S,T) is a Nash Equilibrium if S is a best response to T, and T is a best response to S.
* Nash Equilibria can be **multiply**.