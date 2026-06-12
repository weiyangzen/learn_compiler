# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/conflict.ml

## Purpose
This module explains LR conflicts by reconstructing short derivations that justify the presence of competing shift and reduce actions, writes those explanations to `.conflicts`, then resolves remaining conflicts and performs post-conflict automaton cleanup.

## Important APIs/Data Structures
- There is no exported API; behavior is driven by top-level effects under `Settings.explain`.
- `configuration0 = Item.t * int` and `configuration1 = Item.t * bool * int` model symbolic executions of the LR(0) and LR(1) nondeterministic automata.
- `explain_shift_item` and `explain_reduce_item` are the core derivation builders.
- Helpers `follow` and `follow1` reconstruct explicit derivation trees from predecessor tables.

## Control Flow
For shift explanations, the module breadth-first searches LR(0) item configurations until it reaches a target shift item after consuming the conflict path; it then materializes the shortest predecessor chain into a derivation. For reduce explanations, it performs a similar BFS over LR(1)-style configurations, but tracks whether the conflict token belongs to the propagated lookahead set and annotates epsilon steps as “lookahead appears” or “lookahead is inherited”. Under `Settings.explain`, the module iterates conflicts, constructs a focused partial automaton via `Lr1partial.Run`, classifies the conflict as shift/reduce or reduce/reduce, computes derivations for one shift item and all relevant reduce items, factors common context, prints the explanation, and tolerates unexplainable cases via `Lr1partial.Oops`. After explanation, it runs default conflict resolution, optional extra reductions, and a strict-grammar exit check.

## Dependencies
It depends on `Grammar`, `Settings`, `DependencyGraph`, `Item`, `Production`, `Symbol`, `Terminal`, `Analysis`, `Derivation`, `Lr1`, `Lr1partial`, `Lr0`, `Misc`, `Error`, and `Time`.

## Integration Points
This module sits between automaton construction and backend generation. Its top-level `Lr1.default_conflict_resolution()` and `Lr1.extra_reductions()` calls mutate the automaton that later backends consume.

## Risks
The explanation path depends on properties of canonical or Pager/LALR constructions; some conflicts are intentionally marked unexplainable. Because work happens at top level, enabling `--explain` changes the pipeline by forcing file output and additional automaton exploration. The BFS tables can also become large on complex grammars.

## Test/Build Signals
Useful signals include: `.conflicts` is always recreated when `--explain` is on, derivations mention the right token and state, common-context factoring reduces repetition, LALR-only artificial conflicts report the expected fallback message, and conflict resolution plus extra reductions still leave the backend with a consistent automaton.
