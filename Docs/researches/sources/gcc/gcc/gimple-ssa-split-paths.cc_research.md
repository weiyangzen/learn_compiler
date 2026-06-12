# Research: sources/gcc/gcc/gimple-ssa-split-paths.cc

## Purpose

This file implements the `split-paths` GIMPLE pass, which duplicates a join block on the path to a loop latch when doing so is likely to expose simplification, DCE, CSE, or jump-threading opportunities. The transformation is targeted at loop backedges and tries to avoid harming if-conversion opportunities.

## Important APIs and Data Structures

- `find_block_to_duplicate_for_splitting_paths(basic_block latch)`: pattern matcher that recognizes the specific control-flow shape the pass is willing to duplicate. It looks for a simple latch fed by a join block in an if/then/else diamond.
- `count_stmts_in_block(basic_block)`: helper used in heuristics to size candidate blocks.
- `poor_ifcvt_candidate_code(...)` and `poor_ifcvt_pred(...)`: heuristics for deciding whether predecessor blocks are poor if-conversion candidates.
- `is_feasible_trace(basic_block bb)`: profitability and safety filter. It rejects blocks that are too large, likely if-convertible, or unlikely to expose useful PHI-driven simplifications.
- `split_paths()`: main transformation driver. It initializes loop and dominance data, scans loops from innermost outward, duplicates qualifying join blocks, and requests loop fixups if irreducible-loop flags may have changed.
- `execute_split_paths()` and `gate_split_paths()`: pass-level wrappers.
- `pass_data_split_paths` and `pass_split_paths`: GCC pass registration objects. The pass requires SSA and finishes with `TODO_update_ssa`.

## Control Flow

- `execute_split_paths()` is the pass entry point. It first bails out if the CFG is too small or if DFS backedge marking finds no backedges.
- It then calls `split_paths()`, which initializes loop optimizer state, original/copy tracking tables, and dominance info.
- For each loop optimized for speed, the pass examines `loop->latch` with `find_block_to_duplicate_for_splitting_paths(...)`.
- The matcher requires a simple latch with one predecessor and one successor, a dominating conditional join block with two normal predecessors and two normal successors, and an enclosing diamond-like shape rooted at the join block's immediate dominator.
- If a candidate block is found, `is_feasible_trace(...)` decides whether duplicating it is worthwhile. It rejects overly large joins, shapes that look good for if-conversion, and joins whose PHIs do not appear to enable later optimization.
- When accepted, `split_paths()` chooses the predecessor with a single successor, calls `transform_duplicate(pred0, bb)`, and marks the function changed.
- If the duplicated join had outgoing `EDGE_IRREDUCIBLE_LOOP` flags, the pass marks loops as needing fixup.
- Finalization releases loop optimizer state and original/copy tables. On change, `execute_split_paths()` frees dominator info and returns `TODO_cleanup_cfg`; the pass framework separately requests `TODO_update_ssa`.

## Dependencies

- Uses GCC CFG and loop infrastructure: `basic_block`, predecessor/successor edge access, dominance queries, loop descriptors, backedge marking, and loop optimizer setup/finalization.
- Depends on block-duplication support such as `transform_duplicate(...)` and original/copy bookkeeping.
- Uses GIMPLE statement inspection for terminators, PHIs, debug filtering, and assignment classification.
- Reads optimization parameters and flags such as `param_max_jump_thread_duplication_stmts` and `flag_split_paths`.

## Integration Points

- Registered as the `"split-paths"` pass via `make_pass_split_paths(...)`.
- Designed to run on SSA-form GIMPLE with a valid CFG and loop structure.
- Its duplication is explicitly meant to set up later scalar optimizations, jump threading, and simplification rather than to realize a direct code-generation win by itself.
- Dump output under `dump_file` and `TDF_DETAILS` explains why candidates are rejected or duplicated, which is important because the pass is heavily heuristic.

## Risks

- The transformation only recognizes a narrow diamond-to-latch pattern. Small CFG shape changes elsewhere can prevent it from firing even when a human would expect equivalent behavior.
- Profitability is heuristic and loop-speed gated. Mis-tuned heuristics can either miss profitable duplication or create code growth without enough downstream simplification.
- The pass deliberately tries not to interfere with if-conversion, but that decision is based on local heuristics such as block size, PHI counts, and simple opcode checks rather than a full later-pass model.
- CFG and loop metadata must remain coherent across duplication. The special handling for irreducible-loop edges shows that the transformation can affect loop structure in nontrivial ways.

## Test/Build Signals

- The pass can be gated entirely by `flag_split_paths`, so enabling/disabling that option is the first behavioral switch.
- Detailed dump output reports why a block is too large, looks if-convertible, lacks useful PHIs, or is being duplicated.
- A successful transformation returns `TODO_cleanup_cfg`, while the pass descriptor also requests `TODO_update_ssa`, making SSA repair and CFG cleanup downstream signals that duplication occurred.
