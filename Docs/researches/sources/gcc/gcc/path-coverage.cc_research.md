# Research: sources/gcc/gcc/path-coverage.cc

## Purpose

`path-coverage.cc` implements GCC’s prime-path coverage instrumentation for `-fpath-coverage`. It computes prime paths through a function’s CFG, maps them onto compact bitsets stored in gcov counters, and inserts GIMPLE instrumentation that tracks active paths through the CFG and flushes completed paths into global coverage counters. The implementation is designed to cope with explosive path growth, abnormal edges, loops, and the limited bit width of gcov counter types.

## Important APIs and Data Structures

- External helpers declared at the top:
  - `mark_dfs_back_edges(function *)`
  - `prime_paths(graph *, size_t)`
- CFG/graph conversion helpers:
  - `cfg_as_graph(function *)`
  - `find_prime_paths(function *)`
  - `edge_between(function *, int, int)`
  - `topsort(function *)`
- Hash-key aliases:
  - `bucket_hash<T>`
  - `edge_hash`
  - `block_hash`
  These index maps by `{edge or basic_block, bucket_id}`.
- Bitset-flow helpers:
  - `union_incoming_bit_and`
  - `can_change_path_p`
  - `all_bits_set_p`
- Abnormal-edge-safe insertion helpers:
  - `safe_insert_zero_phi_arg`
  - `safe_insert_ior`
  - `flush_on_edges`
  - `flush_on_gsi`
- Loop/backedge fixup support:
  - `struct fixup`
  - `fixup_noop`
  - `fixup_and`
- Main entry point:
  - `instrument_prime_paths(function *fn)` returns the number of instrumented paths.

## Control Flow

The algorithm starts in `instrument_prime_paths`. It marks DFS back edges, derives prime paths with `find_prime_paths`, and bails out with a warning if the path count exceeds `path_coverage_limit` and path generation returns empty. If coverage counters can be allocated, it computes the gcov bucket geometry from `get_gcov_type()`, then populates three maps:

- `ands`: per-edge path-bit masks indicating which paths survive traversal of that edge.
- `iors`: per-block masks marking where paths begin.
- `flushes`: per-block masks marking where paths end and must be committed to global counters.

The function then processes basic blocks in topological order ignoring back edges. For each block and each bucket, it determines the entry SSA name for the live-path bitset. Straight-line blocks can often reuse predecessor state without emitting code. Join points may require phis, and incoming edges may require `BIT_AND_EXPR` masks to filter the current live-path set. Back edges are special: their predecessor exit SSA names do not yet exist when the loop header is processed, so the pass records `fixup` tasks and resolves them afterward.

After the incoming-path state is established, the block may OR in the set of paths that start at that block via `safe_insert_ior`. The resulting SSA name becomes the block’s exit state for that bucket.

Once all exit SSA names exist, the pass applies deferred `fixup` tasks, materializing any delayed `AND` instructions on back edges and filling phi arguments.

Finally, it emits flush code for buckets whose paths end in each block. For ordinary blocks it inserts code at a `gimple_stmt_iterator` via `flush_on_gsi`; for blocks with abnormal predecessors it instruments incoming edges individually with `flush_on_edges`. The flush code loads the global path counter bucket, optionally masks the local path state, and then updates the global counter either with atomic fetch-or builtins or with load/OR/store sequences depending on `flag_profile_update`.

## Dependencies

- CFG and graph analysis: `basic-block.h`, `cfg.h`, `tree-cfg.h`, `cfganal.h`, `graphds.h`, `sbitmap.h`.
- GIMPLE and SSA editing: `gimple.h`, `gimple-iterator.h`, `gimplify.h`, `ssa.h`.
- Coverage and profiling infrastructure: `coverage.h`, `tree_coverage_counter_ref`, `coverage_counter_alloc`, gcov type helpers, and `flag_profile_update`.
- General compiler support: `diagnostic-core.h`, `hash-map.h`, `bitmap.h`, `vec.h`, `target.h`, `memmodel.h`.

## Integration Points

- The file is part of GCC’s gcov instrumentation pipeline and integrates with gcov counters through `GCOV_COUNTER_PATHS`.
- It depends on `prime_paths` and DFS back-edge marking supplied elsewhere, so it is a consumer of CFG-path analysis rather than the producer of the path enumeration algorithm itself.
- The generated instrumentation is GIMPLE/SSA-based and therefore must run in a compiler phase where CFG and SSA editing are legal and where gcov runtime support is already integrated.
- Atomic update support is selected dynamically by `flag_profile_update`, tying this pass to GCC’s broader profile-update policy.

## Risks

- Prime-path counts grow combinatorially with CFG complexity. The file explicitly handles this by giving up when limits are exceeded, but compile-time and object-size sensitivity remain inherent risks.
- Abnormal edges and `returns_twice` blocks complicate insertion rules substantially. The helper logic avoids illegal placements, but this area is fragile because ordinary edge splitting/insertion assumptions do not hold.
- Bucketization over gcov counter precision is correctness-critical. Off-by-one or masking mistakes would silently corrupt path identities across large functions.
- Topological processing intentionally ignores back edges and later patches them with `fixup`s. Errors in the deferred-resolution logic could create malformed phis or missing edge instrumentation in loops.
- Some CFG paths involving abnormal edges are intentionally ignored because gcov/profile support is not fully aware of them. This preserves compatibility but means the path model is knowingly incomplete for constructs such as `setjmp`/`longjmp`.

## Test/Build Signals

- The implementation contains many `gcc_assert`, `gcc_checking_assert`, and `gcc_unreachable` checks around CFG assumptions, phi creation, and SSA lookup, so checking builds should catch structural mistakes early.
- The warning path `"paths exceeding limit, giving up path coverage"` is an explicit observable behavior that tests can target.
- Meaningful validation requires coverage-oriented tests for:
  - simple acyclic CFGs,
  - loops/back edges,
  - single-vertex and exit-heavy functions,
  - abnormal/returns_twice control flow,
  - atomic versus non-atomic profile updates,
  - large path sets spanning multiple gcov buckets.
- Because the pass edits GIMPLE and SSA directly, successful SSA verification and correct gcov output are the primary end-to-end correctness signals.
