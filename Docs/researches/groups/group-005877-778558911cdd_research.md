## `sources/llvm-project/clang/test/OpenMP/irbuilder_simd_aligned.cpp`
- Purpose: regression test for IRBuilder-based lowering of `#pragma omp simd` with `aligned(...)` clauses and a second plain `simd` loop.
- Important symbols/config: `simple`, local structs `S`/`P`, `N=32`; RUN line uses `-fopenmp-enable-irbuilder -fopenmp-version=50 -emit-llvm`; FileCheck expects `llvm.assume` alignment facts for `a`, `p`, and stack array `D`, plus `!llvm.access.group` and vectorization metadata.
- Integration/risk/study notes: validates that IRBuilder emits helper capture functions (`__captured_stmt*`) for trip count and induction mapping and preserves OpenMP SIMD metadata; risk area is mis-propagation of alignment or access-group metadata, which would silently change vectorization legality/performance.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_simdlen.cpp`
- Purpose: checks `#pragma omp simd simdlen(3)` lowering and confirms the following plain `simd` loop keeps default vectorization metadata.
- Important symbols/config: `simple`, `S`, `P`; OpenMP 4.5 mode; key expectation is `!llvm.loop.vectorize.width, i32 3` attached only to the first OpenMP loop.
- Integration/risk/study notes: depends on IRBuilder, LLVM loop metadata, and generated capture helpers; main risk is losing the explicit SIMD width or leaking it to unrelated loops.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_simdlen_safelen.cpp`
- Purpose: verifies combined `safelen(3) simdlen(2)` handling for IRBuilder-generated SIMD loops.
- Important symbols/config: same `simple` pattern as prior file, but FileCheck only requires `vectorize.enable` and `vectorize.width = 2`; there is no parallel-access metadata on the first loop body in the checked IR.
- Integration/risk/study notes: demonstrates precedence of emitted vector width from `simdlen`; study point is that `safelen` is not directly asserted here, so the test is narrower than the pragma surface suggests.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_full.c`
- Purpose: tests `#pragma omp unroll full` lowering through IRBuilder on a tiny fixed-trip loop.
- Important symbols/config: `unroll_full`, two generated capture helpers, and a standard logical-to-physical induction remap; no explicit unroll metadata is checked, only the transformed tiled OpenMP loop structure.
- Integration/risk/study notes: this is primarily a shape test for IRBuilder’s unroll transformation pipeline; risk is that “full” unroll semantics may regress without being caught if the control-flow shape still matches.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_heuristic.c`
- Purpose: checks heuristic `#pragma omp unroll` lowering for a larger constant-trip loop (`128` iterations).
- Important symbols/config: `unroll_heuristic`; same captured-loop skeleton as the full-unroll test, but with larger stop bound in `__captured_stmt`.
- Integration/risk/study notes: confirms directive acceptance and baseline loop lowering, not the final optimizer’s exact unroll factor; useful as a front-end/IRBuilder acceptance test more than a performance test.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_partial_factor.c`
- Purpose: tests `#pragma omp unroll partial(3)` on a 2-iteration loop.
- Important symbols/config: `unroll_partial_factor`; despite factor `3`, the checked IR remains a simple OpenMP loop skeleton without visible tiling because the trip count is only `2`.
- Integration/risk/study notes: good edge-case coverage for factor > trip count; risk is that semantic mismatches around partial factors may hide behind unchanged-looking IR.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_partial_factor_for.c`
- Purpose: validates interaction of `#pragma omp for` with nested `#pragma omp unroll partial(13)`.
- Important symbols/config: `unroll_partial_heuristic_for`; key runtime deps are `__kmpc_global_thread_num`, `__kmpc_for_static_init_4u`, `__kmpc_for_static_fini`, `__kmpc_barrier`; IRBuilder tiles the logical iteration space into floor/tile loops with chunk size `13`.
- Integration/risk/study notes: this is a stronger transformation test because the unroll factor is visible in IR arithmetic; risk areas are off-by-one remainder handling and barrier/static-schedule placement.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_partial_factor_for_collapse.c`
- Purpose: checks partial unrolling inside an inner loop nested under `#pragma omp for collapse(2)`.
- Important symbols/config: `unroll_partial_factor_for_collapse`; uses 64-bit collapsed induction (`DOTOMP_IV`) and reconstructs `i` plus unrolled `j` tiles of width `4`; runtime uses `__kmpc_for_static_init_8`.
- Integration/risk/study notes: combines collapse mapping with unroll tiling, making it sensitive to index reconstruction bugs; study point is how collapsed iteration space is decomposed back into `i` and `j`.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_partial_heuristic.c`
- Purpose: heuristic partial-unroll test for a standalone 2-iteration loop.
- Important symbols/config: `unroll_partial_heuristic`; structure matches other small unroll tests and does not expose a chosen factor in checked IR.
- Integration/risk/study notes: mostly ensures the directive parses and lowers under IRBuilder; low observability of the heuristic is the main limitation.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_partial_heuristic_constant_for.c`
- Purpose: tests heuristic partial unrolling on an `omp for` with constant trip count `128` and a heavier loop body including external call `sind`.
- Important symbols/config: explicit TODO notes heuristic does not exploit constant trip count fully; checked IR shows tiling factor `4`; dependencies include OpenMP runtime and external math-like symbol `sind`.
- Integration/risk/study notes: valuable because call-heavy bodies often influence unroll heuristics; the embedded TODO documents a known optimization gap and sets reviewer expectations.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_partial_heuristic_for_collapse.c`
- Purpose: heuristic partial unroll test within `omp for collapse(2)` over outer `i` and inner fixed-size `j`.
- Important symbols/config: `unroll_partial_heuristic_for`; collapsed schedule uses 64-bit runtime init and reconstructs `i` plus an unrolled `j` tile width of `2`; body includes `sind` and multiple array loads.
- Integration/risk/study notes: exercises the most complex path here: collapse mapping, heuristic tiling, and nontrivial body; remainder/tile-bound checks are the likely regression point.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_partial_heuristic_runtime_for.c`
- Purpose: same heuristic partial-unroll scenario as the constant case, but with runtime trip count `n`.
- Important symbols/config: `unroll_partial_heuristic_runtime_for`; capture helper reads `n` from context; checked IR still tiles by factor `4` before static scheduling.
- Integration/risk/study notes: confirms heuristic choice is independent of compile-time-known trip count in this setup; useful contrast with the TODO in the constant-trip test.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_unroll_partial_factor.c`
- Purpose: checks `omp for` plus `unroll partial(2)` on a 2-iteration loop.
- Important symbols/config: `unroll_partial_factor_for`; IR shows explicit floor/tile decomposition with factor `2` and runtime static scheduling calls.
- Integration/risk/study notes: verifies that even tiny loops on `omp for` go through the tiled partial-unroll lowering path; good for catching degenerate remainder logic.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_unroll_partial_heuristic.c`
- Purpose: tests stacked `#pragma omp unroll partial` directives on the same loop.
- Important symbols/config: `unroll_unroll_partial_heuristic`; checked IR tiles by `8`, implying compounded or repeated heuristic application is observable in the front-end lowering.
- Integration/risk/study notes: this is a directive-composition regression test; main risk is duplicate pragmas being ignored, merged incorrectly, or over-applied.

## `sources/llvm-project/clang/test/OpenMP/linking.c`
- Purpose: driver test for linker arguments produced by `-fopenmp`, `-fopenmp=libgomp/libomp/libiomp5`, and `-fopenmp-simd`.
- Important symbols/config: `-###` checks only driver command lines; Linux cases expect `-l<default OpenMP lib>` or `-lgomp -lrt`, MSVC cases expect `link.exe`, `-nodefaultlib:vcomp*`, `-libpath`, and correct `-defaultlib`; `-fopenmp-simd` must not link any OpenMP runtime.
- Integration/risk/study notes: depends on target triple selection and driver logic rather than codegen; strong coverage for runtime selection/override behavior, but comments note `DEFAULT_OPENMP_LIB` still reflects configure-time substitution expectations.

## `sources/llvm-project/clang/test/OpenMP/lit.local.cfg`
- Purpose: local lit configuration for the OpenMP test directory.
- Important symbols/config: inserts a `FileCheck --allow-unused-prefixes` substitution via `ToolSubst`, and marks z/OS targets unsupported with a regex on `config.target_triple`.
- Integration/risk/study notes: this affects all sibling tests by relaxing FileCheck prefix strictness and filtering unsupported platforms; changing it can alter many test outcomes at once.

## `sources/llvm-project/clang/test/OpenMP/loop_bind_codegen.cpp`
- Purpose: codegen regression test for OpenMP 5 `loop bind(parallel|teams|thread)` in enclosed and orphan forms.
- Important symbols/config: functions `parallel_loop`, `parallel_loop_orphan`, `teams_loop`, `thread_loop`, `thread_loop_orphan`; checks for runtime entry points such as `__kmpc_fork_call`, `__kmpc_fork_teams`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`, and barriers.
- Integration/risk/study notes: maps binding kinds to different runtime lowering patterns; orphan `bind(parallel)` becomes a static-for in the current thread, while `bind(thread)` stays purely local.

## `sources/llvm-project/clang/test/OpenMP/loop_bind_enclosed.cpp`
- Purpose: verifies `omp loop` behavior when enclosed by `taskgroup`, `taskwait`, `single`, ordered/concurrent `for`, and cancel regions.
- Important symbols/config: functions model specific nesting contexts and check runtime calls like `__kmpc_taskgroup`, `__kmpc_end_taskgroup`, `__kmpc_omp_taskwait`, `__kmpc_single`, `__kmpc_end_single`, `__kmpc_cancel`, `__kmpc_cancel_barrier`.
- Integration/risk/study notes: this is about legal lowering in nontrivial region stacks; cancellation paths are especially fragile because they mix normal loop codegen with control-flow exits and barriers.

## `sources/llvm-project/clang/test/OpenMP/loop_bind_messages.cpp`
- Purpose: semantic diagnostics test for valid and invalid `omp loop` binding/nesting.
- Important symbols/config: expected-error annotations cover missing `bind` on orphan loops, illegal close nesting inside `parallel for`, `for`, `sections`, `target teams distribute parallel for`, `teams loop`, and illegal `reduction` on `bind(teams)`.
- Integration/risk/study notes: this file documents the user-facing rule set more clearly than the codegen tests; good study target for OpenMP `loop` binding constraints and error wording stability.

## `sources/llvm-project/clang/test/OpenMP/loop_collapse_1.c`
- Purpose: front-end diagnostics for `collapse` on imperfectly nested C loops.
- Important symbols/config: errors are triggered when inner-loop increment or condition uses variables (`jb`, `cx`) defined in enclosing loop bodies.
- Integration/risk/study notes: captures a key restriction of collapse analysis: loop control expressions must not depend on body-local state from outer collapsed levels.

## `sources/llvm-project/clang/test/OpenMP/loop_collapse_2.cpp`
- Purpose: C++ variant of imperfect-nesting collapse diagnostics, including range-for cases.
- Important symbols/config: `fakevector<T>` supplies range iterators; expected errors target body-defined variables (`jb`, `cx`) and range-init dependence on `myvec3`.
- Integration/risk/study notes: useful for checking that the same collapse legality rules apply across classic `for` and range-for lowering; iterator-based nests are an easy regression surface.

## `sources/llvm-project/clang/test/OpenMP/loop_collapse_codegen.cpp`
- Purpose: large IR codegen test for collapsed triangular, mixed, target-parallel, and rectangular loop nests under OpenMP 6 lowering.
- Important symbols/config: autogenerated FileCheck asserts detailed linearization and inverse-mapping math in outlined functions for `triangular_loop_1/2/3`, `mixed_loop`, and `rectangular_loop`; depends heavily on `__kmpc_for_static_init_*` and reconstructed induction variables from a single collapsed IV.
- Integration/risk/study notes: this is the most ABI/tooling-relevant file in the set because it locks down exact index arithmetic for non-rectangular spaces; risks are sign/zero-extension mistakes, off-by-one bounds, and target-vs-host lowering differences.
