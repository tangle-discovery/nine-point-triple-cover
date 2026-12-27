# Covering design C(9,5,3) — 12 blocks (optimum)

Schema: `blocks` — list of 12 blocks, each a list of 5 distinct integers in 1..9; every 3-subset of 1..9 lies in at least one block. Direction minimize; certificate tier exact; bound direction upper; reference score 12.

Built by randomized local search (independent construction, no catalog fetch): start from 12 random 5-subsets of {1..9}; repeatedly pick a random uncovered 3-subset and replace a random block with a block covering it; restart on new seed until all 84 triples are covered (solver recorded in `solver.py.md`). Independently re-verified with python3/itertools: all C(9,3)=84 triples of {1..9} covered; 12 blocks; each block 5 distinct points.

C(9,5,3) = 12 (La Jolla Covering Repository: size 12, lower bound 12), so this meets the proven optimum. The explicit blocks meet the reference value of 12.

```json
{"blocks": [[1, 2, 3, 4, 7], [1, 2, 3, 5, 9], [1, 2, 5, 7, 8], [1, 2, 6, 7, 9], [1, 2, 6, 8, 9], [1, 3, 4, 6, 8], [1, 4, 5, 6, 9], [2, 3, 4, 5, 6], [2, 3, 4, 8, 9], [3, 4, 6, 7, 9], [3, 5, 7, 8, 9], [4, 5, 6, 7, 8]]}
```
