# Research: sources/gcc/gcc/value-prof.cc

## Purpose
This file implements GCC's value-profiling data structures and profile-guided GIMPLE transformations. It both manages histogram attachment to statements and performs optimizations that specialize code based on observed runtime values.

## Important APIs/Data Structures
The central structure is `histogram_value_t`, defined in `value-prof.h`, whose instances are allocated by `gimple_alloc_histogram_value` and attached to statements through a per-function hash table `VALUE_HISTOGRAMS`. Important APIs here include `gimple_add_histogram_value`, `gimple_remove_histogram_value`, `gimple_duplicate_stmt_histograms`, `verify_histograms`, `free_histograms`, `get_nth_most_common_value`, `gimple_value_profile_transformations`, `gimple_find_values_to_profile`, `stringop_block_profile`, `init_node_map`, `del_node_map`, `find_func_by_profile_id`, and `gimple_ic`. Key transformations are `gimple_divmod_fixed_value_transform`, `gimple_mod_pow2_value_transform`, `gimple_mod_subtract_transform`, and `gimple_stringops_transform`.

## Control Flow
The file has two major pipelines. During instrumentation planning, `gimple_find_values_to_profile` scans all statements, delegates to helpers that recognize div/mod, indirect-call, and string-operation opportunities, appends the required histograms, and fills in `n_counters` per histogram type. During profile use, `gimple_value_profile_transformations` walks each statement, fetches attached histograms, and tries transformations in a fixed priority order. Successful transforms usually insert control flow before the original statement, split blocks, assign branch probabilities from profile counts, and then replace the original RHS or call with a profiled fast path plus fallback path. Indirect-call support uses the `profile_id` map from `cgraph_node` to reconstruct likely direct targets, and `gimple_ic` rewrites one indirect call into a compare-and-dispatch CFG diamond with PHI/EH repair. The file also contains integrity routines that verify histogram attachment consistency and release all allocated counters and records.

## Dependencies
The implementation depends on GIMPLE, SSA, CFG utilities, profile counts and probabilities, gcov counter layout, callgraph nodes, LTO/data streaming support, diagnostics, and builtin/function-expansion helpers. It also relies on function-local storage through `VALUE_HISTOGRAMS (fun)` and global profiling configuration flags.

## Integration Points
This file sits between instrumentation generation and profile-guided optimization. It cooperates with `tree-profile.cc` for runtime counter injection, with `coverage` and `gcov` machinery for counter numbering, with the callgraph for indirect-call specialization, and with later optimization passes that consume block probabilities and simplified code shape.

## Risks
The code is sensitive to both IR correctness and profile quality. Incorrect histogram maintenance can leak dead data or mismatch statements after cloning/moving. Transformations must update CFG, SSA, PHIs, EH edges, and probabilities consistently. Profile corruption or incompatible reproducibility modes can invalidate counters, so the file includes explicit correction and rejection paths. Because the optimization order is fixed, adding a new transform can also change existing behavior unexpectedly.

## Test/Build Signals
The file provides strong internal verification through `verify_histograms`, which checks that all histogram chains are reachable from their owning statements and that statement pointers match. Beyond that, profile-guided optimization tests, gcov/profile merge tests, and indirect-call/stringop specialization tests are the main correctness signals. There are no local selftests.
