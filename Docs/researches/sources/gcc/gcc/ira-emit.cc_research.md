# Research: sources/gcc/gcc/ira-emit.cc

## Purpose
`ira-emit.cc` rewrites RTL after regional allocation when the same pseudo has different assignments across loop regions. It renames pseudos inside regions, builds move plans on block/edge boundaries, emits the actual shuffle insns, and updates IRA's internal live-range/copy/cost model so later passes see the inserted code.

## Important APIs/data structures
- `struct ira_emit_data`: per-allocno emit metadata stored in `ALLOCNO_ADD_DATA`, including final RTL reg, rename flags, and loop-exit memory-move optimization markers.
- `ira_initiate_emit_data()` / `ira_finish_emit_data()`: lifetime management for emit metadata.
- `struct move`: represents one border move from `from` allocno to `to` allocno, with dependency edges and the emitted insn sequence.
- `at_bb_start`, `at_bb_end`, and `edge->aux`: staging areas for move lists placed at block starts, block ends, and CFG edges.
- `change_loop()`: top-down loop-tree rewrite that renames allocno pseudos where region-local allocation differs from parent allocation.
- `generate_edge_moves()`: compares source and destination region allocnos and creates move work for live pseudos crossing region boundaries.
- `modify_move_list()`: removes redundant moves, topologically orders dependent hard-reg moves, and breaks cycles by creating temporary memory allocnos.
- `emit_move_list()` / `emit_moves()`: turn move plans into RTL insns and accumulate resulting load/store/shuffle costs.
- `add_ranges_and_copies()`: extends live ranges, conflicts, and allocno copies to account for the inserted shuffles.

## Control flow
- `ira_emit(bool loops_p)` is the public entry point.
- It first seeds every allocno's emitted RTL register from `regno_reg_rtx`.
- If `loops_p` is false, the function returns immediately because no regional rewriting is needed.
- Otherwise it:
  1. allocates per-BB move-list arrays and temporary bitmaps;
  2. traverses the loop tree with `change_loop()` to rename allocnos that need separate pseudos;
  3. records rename-summary flags with `set_allocno_somewhere_renamed_p()`;
  4. computes loop-entry anomalies via `setup_entered_from_non_parent_p()`;
  5. scans CFG edges and creates move lists with `generate_edge_moves()`;
  6. deduplicates identical edge move lists into block-local lists with `unify_moves()`;
  7. emits RTL for all remaining move lists through `emit_moves()`;
  8. updates IRA analysis structures with `add_ranges_and_copies()`;
  9. frees move lists, commits edge insertions, and re-recognizes insns with `recog_memoized()`.
- `change_loop()` does two logically separate rewrites:
  - for border allocnos, it creates new pseudos when parent and child regions cannot safely share a register identity;
  - for local allocnos with reused original regnos in sibling loops, it renames one side to avoid collisions.
- `generate_edge_moves()` creates moves only for pseudos live on both sides of an inter-region edge. It can suppress exit stores when `store_can_be_removed_p()` proves the destination memory restore is redundant.
- `modify_move_list()` first computes hard-reg dependencies between moves, then depth-first topologically sorts them, then breaks cycles by creating fresh spilled temporary allocnos and extra moves.
- `emit_move_list()` emits each move sequence with `emit_move_insn()`, forces recog codes for reload/LRA, updates equivalence info for LRA shuffles, and charges load/store/register-move costs to IRA totals.
- `add_range_and_copies_from_move_list()` synthesizes new program points and live ranges around inserted moves, allocates conflict storage when needed, updates parent allocno costs, and adds `ira_copy_t` edges representing the new move relationships.

## Dependencies
- IRA shared structures from `ira-int.h`: allocnos, objects, loop tree, emit-data accessors, copies, live-range helpers, and cost helpers.
- GCC CFG/RTL infrastructure: `cfgrtl.h`, `cfgbuild.h`, `cfgloop.h`, `df.h`, `expr.h`, `reload.h`.
- Dataflow liveness (`df_get_live_in`, `df_get_live_out`) to determine which pseudos need border shuffles.
- Register-equivalence and reload machinery, including `grow_reg_equivs`, `reg_equiv_init`, and `ira_update_equiv_info_by_shuffle_insn`.
- Earlier IRA phases that computed region assignments, allocno classes, hard-reg assignments, and live ranges.

## Integration points
- Bridges regional coloring results to real RTL, making different parent/child assignments representable to later reload/LRA phases.
- Creates additional allocnos and objects through `ira_create_allocno`, `ira_create_allocno_objects`, and `create_new_allocno`, so downstream passes must tolerate new pseudo identities introduced after initial allocation.
- Extends the live-range and copy graph consumed by conflict analysis, coalescing heuristics, and later IRA bookkeeping.
- Updates global IRA cost totals (`ira_overall_cost`, `ira_load_cost`, `ira_store_cost`, `ira_shuffle_cost`, `ira_move_loops_num`, `ira_additional_jumps_num`) used for diagnostics and heuristics.
- Relies on `ira_rebuild_start_finish_chains()` behavior in `ira-lives.cc` semantics because emitted moves add new program points and live ranges.

## Risks
- Incorrect renaming or move insertion can mis-handle the same logical pseudo across loop borders, producing wrong-code rather than just poor allocation.
- Cycle breaking in `modify_move_list()` creates temporary allocnos forced to memory; mistakes there can corrupt dependencies or overconstrain conflicts.
- The file assumes careful coordination with reload/LRA recognition and reg equivalence handling; missing `recog_memoized()` or equivalence updates can break later reload logic.
- Store-removal optimization on loop exits is profitable but subtle because it depends on value preservation across regions and on later flattening assumptions.
- Move unification rewrites edge-local logic into BB-local logic; CFG corner cases like abnormal edges and control-flow-ending insns are explicitly guarded and easy to regress.

## Test/build signals
- No standalone tests are embedded here; validation is through GCC bootstrap/build success and runtime correctness on region-heavy register-allocation cases.
- Strong regression signals include:
  - failures in loop-heavy code with different inner/outer allocations;
  - incorrect spill/reload behavior after IRA on LRA targets;
  - unexpected increases in inserted jumps or shuffle counts;
  - IRA verbose dumps showing missing border moves or suspicious temporary allocnos.
- Build-time breakage is likely if emit-data lifetime, new allocno creation, or CFG insertion APIs drift out of sync with the rest of GCC.
