# Research: sources/gcc/gcc/tree-ssa-loop-ch.cc

## Purpose
This file implements GCC’s tree-level loop header copying pass (`ch`) and its more aggressive vectorization-oriented variant (`ch_vect`). The pass duplicates selected loop-header basic blocks into the preheader so loops move toward do-while form, expose invariant or first-iteration-static exits, reduce entry overhead, and create shapes that later if-conversion and vectorization handle better.

## Important APIs/Data Structures
- Range reasoning helpers:
  `get_range_query`, `static_loop_exit`, and `loop_static_stmt_p` build path-sensitive ranger queries over the preheader-to-header path to identify statements or exits that are constant in the first iteration.
- Statement classification helpers:
  `loop_invariant_op_p`, `loop_static_op_p`, and `loop_combined_static_and_iv_p` encode per-statement flags through `gimple_uid` bits.
- Decision engine:
  `enum ch_decision` plus `should_duplicate_loop_header_p` classify a header as impossible, merely possible, zero-cost possible, clear win, or win due to invariant-exit elimination.
- Loop-shape/profile helpers:
  `do_while_loop_p`, `update_profile_after_ch`, and `ch_order_loops`.
- Pass classes:
  `ch_base`, `pass_ch`, and `pass_ch_vect`, with the shared `copy_headers` driver and `process_loop_p` policy hook.
- Candidate bookkeeping in `copy_headers` uses per-loop records containing loop pointer, number of headers to copy, and sets of `invariant_exits` / `static_exits`.

## Control Flow
`pass_ch::execute` initializes loop and scalar-evolution infrastructure, calls `copy_headers`, then finalizes loop state. `pass_ch_vect::execute` reuses the same copying logic but assumes loop infrastructure is already available.

`ch_base::copy_headers` is the main driver. It skips trivial cases, marks DFS backedges, instantiates a `gimple_ranger`, and iterates loops. For each loop it:
- rejects loops without exits or failing `process_loop_p`,
- estimates max iterations and can mark non-looping loops for unlooping,
- walks down the header chain with `should_duplicate_loop_header_p`, decrementing an instruction budget and recording how many consecutive headers look profitable,
- prefers profitable copies, may extend to preserve do-while form, and may include extra zero-cost headers.

`should_duplicate_loop_header_p` is the file’s core profitability/safety routine. It rejects headers with wrong CFG shape, calls, or too much code size, classifies PHIs and statements as invariant/static via ranger and loop membership, identifies combined static-plus-invariant boolean computations, and determines whether the terminating conditional has a static first-iteration outcome or a loop-invariant exit. Those facts are stored in the exit hash sets so profile and CFG updates can be repaired later.

For selected candidates, `copy_headers` collects the header chain, ensures the in-loop successor has a single predecessor, then duplicates the SEME region from preheader entry to the chosen exit using `gimple_duplicate_seme_region`. It updates copied and in-loop edge probabilities with `update_profile_after_ch`, suppresses strict-overflow warnings on copied comparisons where necessary, rewrites loop header/latch pointers, and adjusts loop-iteration metadata or fully unloops loops whose remaining iteration count became zero or one.

When any copy happened, the pass updates SSA and then runs value numbering (`do_rpo_vn`) from each copied entry to loop exits to clean up now-redundant copied tests. Finally, if some loops were proven not to loop, it unloops them and repairs loop-closed SSA as needed.

## Dependencies
- Loop infrastructure: `cfgloop.h`, `tree-ssa-loop-manip.h`, `tree-ssa-loop-niter.h`, `tree-scalar-evolution.h`.
- Range analysis: `gimple-range.h`, `gimple-range-path.h`, `value-range.h`, `gimple_ranger`, `path_range_query`.
- CFG/GIMPLE duplication helpers: `tree-ssa-threadedge.h`, `propagate_threaded_block_debug_into`, `gimple_duplicate_seme_region`, `split_edge`.
- SSA maintenance and cleanup: `tree-into-ssa.h`, `tree-ssa-sccvn.h`, `update_ssa`, `do_rpo_vn`.
- Profile and iteration accounting helpers such as `update_bb_profile_for_threading`, `adjust_loop_info_after_peeling`, and `scale_loop_profile`.

## Integration Points
- Registered as two GIMPLE passes: `"ch"` and `"ch_vect"`.
- `pass_ch` is the general loop-header-copying pass gated by `flag_tree_ch`.
- `pass_ch_vect` is a targeted pre-vectorization variant gated by vectorization settings and restricted to loops where header copying may enable vectorization; it skips loops with multiple exits and loops already in do-while form.
- The pass relies on later CFG cleanup and on SSA/value-numbering updates immediately after duplication.
- Its transformations directly prepare loops for if-conversion, vectorization, and loop-invariant exit simplification.

## Risks
- Profitability relies on a mix of code-size estimates, ranger-proved first-iteration constants, and profile heuristics; poor estimates can increase code size or disturb hot-path probabilities.
- The pass encodes temporary classification bits in `gimple_uid`, so other code must not assume those bits are free during execution.
- Profile repair for static and invariant exits is specialized to the common duplicated-header pattern; unusual multi-exit shapes could be fragile if future changes broaden candidate selection.
- Header duplication can interact with undefined signed overflow assumptions, which is why the pass explicitly suppresses some `-Wstrict-overflow` warnings on copied conditions.
- Loop metadata repair is non-trivial: latch/header updates, peeling adjustments, optional unlooping, and loop-closed SSA restoration all have to stay consistent.

## Test/Build Signals
- The file emits extensive `dump_file`/`TDF_DETAILS` tracing for rejection reasons, invariant/static classification, chosen wins, do-while detection, duplication, and peeling effects.
- Checking builds rely on assertions about CFG shape, successor counts, and exit bookkeeping such as `invariant_exits->is_empty()`.
- Successful transformations should be visible in loop dumps as copied header blocks in the preheader, simplified first-iteration exits, and loops transitioning into do-while form.
- Regressions are likely to appear in vectorization enablement tests, loop-optimization profile tests, strict-overflow warning behavior, or SSA verification after loop rewriting.
