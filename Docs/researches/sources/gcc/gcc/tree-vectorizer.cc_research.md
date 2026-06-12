# Research: sources/gcc/gcc/tree-vectorizer.cc

## Purpose
This file is the driver and pass-registration layer for GCC's tree vectorization pipeline. It coordinates loop vectorization, loop-aware SLP, standalone basic-block SLP, SIMD helper cleanup, vectorization bookkeeping, and target-facing cost reporting. It does not contain most detailed transformation logic; instead it orchestrates analysis and transformation routines that live in other vectorizer source files.

## Important APIs/Data Structures
- Global location state:
  - `dump_user_location_t vect_location`
  - `auto_purge_vect_location::~auto_purge_vect_location()` clears the global after use to avoid stale GC-backed locations.
- Cost reporting:
  - `dump_stmt_cost(...)`
  - `class vector_costs` method implementations later in the file, including `add_stmt_cost`, `add_slp_cost`, and cost comparison helpers.
- SIMD bookkeeping hashes:
  - `class simduid_to_vf`: maps OpenMP SIMD identifiers to vectorization factors.
  - `struct simd_array_to_simduid`: maps temporary OMP SIMD arrays to simduid values.
- Loop-vectorization driver flow:
  - `vect_loop_vectorized_call`
  - `vect_loop_dist_alias_call`
  - `set_uid_loop_bbs`
  - `vect_transform_loops`
  - `try_vectorize_loop_1`
  - `try_vectorize_loop`
- Pass classes and factories:
  - `pass_vectorize` / `make_pass_vectorize`
  - `pass_simduid_cleanup` / `make_pass_simduid_cleanup`
  - `pass_slp_vectorize` / `make_pass_slp_vectorize`
  - `pass_ipa_increase_alignment` / `make_pass_ipa_increase_alignment`

## Control Flow
The file starts by defining common utilities: location lifetime management and `dump_stmt_cost`, which converts vectorizer-internal cost categories into human-readable dump output.

For loop vectorization, the main per-loop path is `try_vectorize_loop`, which first checks whether loop vectorization is enabled or forced and then delegates to `try_vectorize_loop_1`. That deeper routine establishes `vect_location`, analyzes the loop with `vect_analyze_loop`, handles special if-conversion interactions, respects debug counters, increments vectorized-loop statistics, and invokes `vect_transform_loops` on successful analysis.

`vect_transform_loops` performs the transformation phase for one analyzed loop and its epilogues. It optionally tags loop basic blocks for SIMD bookkeeping, emits optimization dumps describing chosen vector width, calls `vect_transform_loop`, marks the original loop as no longer force-vectorized, and recursively vectorizes any generated epilogue loop. It also accumulates cleanup and SSA-update TODO flags.

`pass_vectorize::execute` is the top-level loop-autovectorization pass. It initializes SLP support, optionally records SIMD array uses, enables ranger, iterates over the function's loops, handles `dont_vectorize` and if-conversion corner cases, invokes `try_vectorize_loop` as appropriate, disables ranger, folds/specializes SIMD helper builtins, shrinks temporary SIMD arrays, updates SSA/CFG when vectorization succeeded, performs targeted VN/CSE within transformed loops, tears down loop-specific `loop_vec_info` state, and finalizes SLP support.

`pass_simduid_cleanup::execute` is a smaller cleanup-only pass for remaining SIMD helper artifacts when loop vectorization did not already fold them away.

`pass_slp_vectorize::execute` is the standalone basic-block SLP entry point. It ensures loop/SCEV context exists when needed, resets statement UIDs and visited flags across the function, initializes SLP support, calls `vect_slp_function(fun)`, finalizes, and tears down temporary loop state if it created it.

The later IPA alignment section computes desirable vector alignments for globals and registers `pass_ipa_increase_alignment`, which raises object alignment when vectorization would benefit and the surrounding options permit it.

## Dependencies
- Broad GCC middle-end dependencies: CFG, GIMPLE, SSA, loop optimizer, SCEV, ranger, internal functions, tree passes, pretty printers, and vectorizer public declarations from `tree-vectorizer.h`.
- The file explicitly delegates most heavy lifting to other vectorizer modules named in the header comments: `tree-vect-loop.cc`, `tree-vect-loop-manip.cc`, `tree-vect-slp.cc`, `tree-vect-stmts.cc`, `tree-vect-data-refs.cc`, and `tree-vect-patterns.cc`.
- Uses target hooks such as `targetm.vectorize.empty_mask_is_expensive`.

## Integration Points
- This is the integration hub between GCC's pass manager and the tree vectorizer subsystem.
- It connects loop analysis (`vect_analyze_loop`) to transformation (`vect_transform_loop`) and then to SSA/CFG maintenance (`rewrite_into_loop_closed_ssa`, TODO flags, VN/CSE cleanup).
- It ties OpenMP SIMD-specific helpers into vectorization via simduid bookkeeping and post-pass folding.
- It exposes pass factory functions consumed by GCC's pass pipeline construction.
- It relies on `tree-vectorizer.h` for shared types like `loop_vec_info`, `stmt_vec_info`, and `vector_costs`, making the header and this driver file the public face of the vectorizer subsystem.

## Risks
- The pass coordinates many conditional cleanups; incorrect TODO flag propagation can leave virtual SSA, loop-closed SSA, or CFG state inconsistent after transformation.
- If-conversion and duplicated-loop handling are fragile. The `dont_vectorize` logic specifically tries to avoid vectorizing both original and cloned loops; mistakes here could double-transform or miss profitable loops.
- `vect_location` is global state, so stale location reuse is a real hazard; the file explicitly uses `auto_purge_vect_location` to mitigate that.
- SIMD builtin folding and array shrinking depend on hash tables built during transformation. Mismatched simduid mappings would corrupt OpenMP SIMD lowering rather than fail locally.
- Because most semantics are delegated to other vectorizer files, this driver can become a source of pipeline-order bugs even when local code looks straightforward.

## Test/Build Signals
- Pass registration metadata (`pass_data_vectorize`, `pass_data_slp_vectorize`, etc.) and TODO flags provide direct build-time signals if GCC pass manager expectations change.
- Vectorization success is surfaced through dump output and `statistics_counter_event(fun, "Vectorized loops", ...)`.
- The file contains many diagnostic and missed-optimization dump hooks; practical regression signals will show up in GCC vectorizer tests through changed dumps, altered loop counts, broken SLP execution, or post-pass SSA verification failures.
