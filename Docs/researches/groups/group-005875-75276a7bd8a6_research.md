## `sources/llvm-project/clang/test/OpenMP/interchange_messages.cpp`
- Purpose: negative parser/semantic test for `#pragma omp interchange`, especially the `permutation(...)` clause and required loop nest shape.
- Important configuration: `-fopenmp-version=60`, `-verify`, `-Wuninitialized`; diagnostics are part of the test contract via `expected-error`, `expected-warning`, and `expected-note`.
- Important symbols: `func()`, templated variants `templated_func`, `templated_func_value_dependent`, `templated_func_type_dependent`, plus `template_inst()` to force instantiation-time diagnostics.
- Dependencies: Clang OpenMP parsing/semantic analysis, constant-expression checking, template instantiation, and diagnostic matching infrastructure.
- Integration role: validates that `interchange` rejects malformed clause syntax, duplicate/invalid permutation indices, non-constant expressions, non-perfect nests, loop-variant bounds, incompatible surrounding directives, and non-`for` statements after the pragma.
- Risks: highly brittle to diagnostic wording and line offsets; duplicates some loop-invariance cases; template cases intentionally distinguish immediate-context vs instantiation-triggered failures.
- Study notes: the permutation bounds reflect discovered loop depth; the test also shows interaction with `omp for collapse(3)` and proves that `interchange` expects a perfectly nested `for` chain.

## `sources/llvm-project/clang/test/OpenMP/interop_ast_print.cpp`
- Purpose: positive coverage for `#pragma omp interop` AST construction, pretty-printing, AST dumping, and PCH reloading.
- Important configuration: multiple `RUN` lines for `-verify`, `-ast-print`, `-ast-dump`, `-emit-pch`, and `-include-pch`; `expected-no-diagnostics`.
- Important symbols: alias `omp_interop_t`, classes `S` and `T`, functions `foo1`, `fooTemp`, `barTemp`, `bar`; clause forms include `init`, `use`, `destroy`, `device`, `depend`, and `prefer_type(...)`.
- Dependencies: Clang AST printer/dumper, PCH serialization, template substitution, and OpenMP interop clause parsing.
- Integration role: confirms canonical printed formatting, AST node kinds (`OMPInteropDirective`, `OMPInitClause`, `OMPUseClause`, `OMPDestroyClause`), member/static-member handling, reference handling, template non-type/type parameter substitution, and mixed string/integer `prefer_type` payloads.
- Risks: printer formatting changes will break `PRINT` checks; dump checks are intentionally shallow and depend on current AST shape/naming.
- Study notes: useful as the clearest “accepted syntax matrix” for interop; compare template sections to see deferred substitution materialize as `SubstNonTypeTemplateParmExpr`.

## `sources/llvm-project/clang/test/OpenMP/interop_codegen.cpp`
- Purpose: codegen smoke test for `omp interop` lowering to target runtime calls across multiple offload targets.
- Important configuration: `-emit-llvm`, several `-fopenmp-targets=...` variants, plus a PowerPC run with `-verify`; `FileCheck` looks only for runtime call presence/order.
- Important symbols: `omp_interop_t`, constants `omp_interop_none`, `omp_ipr_fr_id`, external `omp_get_interop_int`, and `main()`.
- Dependencies: OpenMP target/offload codegen and runtime entry points `__tgt_interop_init`, `__tgt_interop_destroy`, `__tgt_interop_use`.
- Integration role: checks that multiple `init`, `use`, and `destroy` clauses on a single directive produce distinct runtime calls and coexist with later host-side interop queries via `omp_get_interop_int`.
- Risks: narrow coverage; it does not validate arguments deeply, only that expected calls appear; target list broadens backend coverage but still assumes common lowering shape.
- Study notes: the second pragma is the compact example of mixed action clauses on one directive and the expected runtime ordering.

## `sources/llvm-project/clang/test/OpenMP/interop_irbuilder.cpp`
- Purpose: exact LLVM IR regression test for IRBuilder-based lowering of `omp interop` directives, both free function and member-function cases.
- Important configuration: `-emit-llvm` with `FileCheck`; generated checks were produced by `utils/update_cc_test_checks.py`.
- Important symbols: `omp_interop_t`, `test1()`, `struct S::member_test()`, stack temporaries for dependency arrays, and runtime calls `__tgt_interop_init/use/destroy` plus `__kmpc_global_thread_num`.
- Dependencies: IRBuilder OpenMP lowering, `kmp_depend_info` layout, OpenMP runtime ABI, and C++ member access lowering.
- Integration role: verifies encoding of `target` vs `targetsync` as integer flags, propagation of `device(device_id)`, construction of `depend` metadata arrays, `nowait` lowering, and correct address selection for member field `interop`.
- Risks: very brittle to IR shape, temporary naming, and dependence encoding constants (`i8 1`, `i8 3`); any runtime ABI or IRBuilder refactor will require mass check updates.
- Study notes: compare `test1` and `S::member_test` to isolate how field-address computation changes while runtime call patterns stay the same.

## `sources/llvm-project/clang/test/OpenMP/interop_messages.cpp`
- Purpose: negative diagnostic coverage for `omp interop` directive validation in C++, missing-definition mode, and C mode.
- Important configuration: three `RUN` modes gated by `WITHDEF`, `WITHOUTDEF`, and `CTEST`; uses `-verify` in C++11 and C99.
- Important symbols: `omp_interop_t`, `foo`, `S`, `T::static_member_func`, `foo2`, plus C-only `bar()` and `struct S`.
- Dependencies: OpenMP interop parser/semantic checks, name lookup, type checking, clause exclusivity checks, and language-mode-specific rules.
- Integration role: exercises malformed interop type lists, missing declarations, wrong operand kinds/types, const rejection for `init`/`destroy`, `prefer_type` item validation, duplicate clauses, `depend` requiring `targetsync`, duplicate use of the same interop variable across action clauses, duplicate `device`/`nowait`, and different acceptance rules for member expressions in C++ vs C.
- Risks: diagnostic text is heavily specified; several tests depend on nuanced “current class member” handling and could shift with parser recovery changes.
- Study notes: this file is the main behavioral spec for what counts as a valid interop variable expression in different language contexts.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_for_iterator.cpp`
- Purpose: IRBuilder lowering test for `#pragma omp for` over a user-defined iterator loop, not a builtin integer loop.
- Important configuration: `-fopenmp-enable-irbuilder`, `-emit-llvm`; checks were auto-generated with `--function-signature --include-generated-funcs`.
- Important symbols: `struct MyIterator` with copy, increment, subtraction, addition, dereference, and comparison operators; function `workshareloop_iterator`; generated helpers `__captured_stmt` and `__captured_stmt.1`.
- Dependencies: IRBuilder canonicalization of iterator loops, OpenMP static scheduling runtime (`__kmpc_for_static_init_8u`/`fini`/barrier), and overloaded iterator operators.
- Integration role: proves that Clang computes a logical trip count from iterator distance, schedules the logical induction variable, then reconstructs the concrete iterator value per iteration via captured helper functions.
- Risks: assumes iterator difference and stepping lower cleanly to unsigned trip counts; exact helper function structure is fragile under IRBuilder refactors.
- Study notes: `__captured_stmt` computes trip count from `start`, `stop`, and `step`; `__captured_stmt.1` materializes the concrete iterator from the logical OpenMP loop index.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_for_rangefor.cpp`
- Purpose: IRBuilder lowering test for OpenMP worksharing over a C++ range-for source loop.
- Important configuration: same IRBuilder/FileCheck pattern as the iterator test.
- Important symbols: `MyIterator`, `MyRange` with `begin()`/`end()`, `workshareloop_rangefor`, and generated captured helpers.
- Dependencies: C++ range-for desugaring, iterator operations, OpenMP static scheduling runtime, and IRBuilder loop canonicalization.
- Integration role: validates that range construction, `begin`/`end` evaluation, initial dereference, trip-count computation, and logical-to-physical element reconstruction are all lowered before OpenMP scheduling.
- Risks: sensitive to desugaring details such as where `begin`/`end` temporaries are stored and when first dereference occurs; exact captured-context layout may change.
- Study notes: compared with the plain iterator test, this one adds front-end range desugaring on top of the same logical scheduling strategy.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_for_unsigned.c`
- Purpose: baseline IRBuilder regression for an increasing `unsigned` OpenMP `for` loop with non-unit step.
- Important configuration: `-fopenmp-version=45`, `-fopenmp-enable-irbuilder`; checks target `__kmpc_for_static_init_4u`.
- Important symbols: `workshareloop_unsigned`, generated helpers computing trip count and reconstructing `i = 33 + 7 * logical`.
- Dependencies: OpenMP static-schedule runtime for 32-bit unsigned loops and IRBuilder’s arithmetic normalization.
- Integration role: verifies conversion of the user loop into a logical 0-based iteration space, unsigned trip-count calculation `((stop-start)+(step-1))/step`, and reconstruction of the concrete loop variable inside the loop body.
- Risks: unsigned arithmetic and wraparound behavior are central; small canonicalization changes alter helper IR substantially.
- Study notes: this file is the simplest reference for how IRBuilder lowers non-unit-stride unsigned loops.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_for_unsigned_auto.c`
- Purpose: variant of the unsigned loop test for `schedule(auto)`.
- Important configuration: same as above, but checks dispatch-style runtime lowering via `__kmpc_dispatch_init_4u`/`dispatch_next_4u`.
- Important symbols: `workshareloop_unsigned_auto`; runtime schedule constant `1073741862` appears in the check stream.
- Dependencies: OpenMP dispatch scheduling ABI rather than static scheduling ABI.
- Integration role: confirms that `schedule(auto)` uses dispatch initialization, 1-based lower/upper bounds for runtime chunks, and a polling outer loop around the inner logical loop.
- Risks: schedule-kind numeric constants are opaque and ABI-sensitive; this test mostly locks in current lowering convention rather than source semantics.
- Study notes: contrast with the plain unsigned test to see the switch from one-shot static bounds to repeated `dispatch_next` acquisition.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_for_unsigned_down.c`
- Purpose: IRBuilder regression for a decreasing `unsigned` loop (`i -= 7`, condition `i > 33`).
- Important configuration: static schedule path with `__kmpc_for_static_init_4u`.
- Important symbols: `workshareloop_unsigned_down`; helpers use `ugt`, negative step storage (`-7`), and logical-to-physical mapping `start + (-7 * logical)`.
- Dependencies: unsigned comparison/arithmetic lowering for descending loops and OpenMP static scheduling runtime.
- Integration role: checks that IRBuilder flips the trip-count formula for descending unsigned loops and still schedules a forward logical induction variable.
- Risks: descending unsigned loops are easy to mishandle because the source step is negative but the logical schedule remains unsigned/nondecreasing.
- Study notes: this file is the main reference for reverse-direction canonicalization under OpenMP IRBuilder.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_for_unsigned_dynamic.c`
- Purpose: dynamic-schedule variant of the increasing unsigned loop test.
- Important configuration: dispatch scheduling with `schedule(dynamic)`; check constant is `1073741859`.
- Important symbols: `workshareloop_unsigned_dynamic`, `__kmpc_dispatch_init_4u`, `__kmpc_dispatch_next_4u`.
- Dependencies: OpenMP dynamic dispatch runtime path plus the same helper-based trip-count/reconstruction logic as the static baseline.
- Integration role: verifies that only the scheduling ABI changes; logical trip count and concrete index reconstruction remain identical to the base unsigned test.
- Risks: like the `auto` variant, it hard-codes schedule constant values and dispatch-loop shape.
- Study notes: useful paired comparison with `runtime` and `auto`, since the IR differs mostly in schedule selector values.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_for_unsigned_dynamic_chunked.c`
- Purpose: dynamic-schedule regression with an explicit chunk size.
- Important configuration: `schedule(dynamic, 5)`; dispatch init check passes chunk argument `5`.
- Important symbols: `workshareloop_unsigned_dynamic_chunked`; same helper structure as the unchunked dynamic case.
- Dependencies: OpenMP dispatch ABI with explicit chunk parameter.
- Integration role: ensures the chunk expression affects only dispatch initialization while logical trip-count computation and loop-variable reconstruction remain unchanged.
- Risks: low semantic breadth beyond the changed chunk argument; still brittle to runtime constant or call-shape changes.
- Study notes: this is the minimal test showing where user chunk size enters IRBuilder lowering for dynamic schedules.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_for_unsigned_runtime.c`
- Purpose: runtime-schedule variant of the increasing unsigned loop test.
- Important configuration: `schedule(runtime)`; dispatch init constant checked as `1073741861`.
- Important symbols: `workshareloop_unsigned_runtime`; same `dispatch_next` outer loop and captured helpers as other dispatch-based variants.
- Dependencies: runtime-selected scheduling path in the OpenMP runtime ABI.
- Integration role: verifies that IRBuilder emits runtime-dispatch scaffolding without embedding a policy-specific chunking algorithm in the generated loop body.
- Risks: again dependent on opaque schedule selector encoding and exact dispatch loop structure.
- Study notes: best read alongside `dynamic` and `auto`; the principal signal is the schedule constant passed to `__kmpc_dispatch_init_4u`.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_for_unsigned_static_chunked.c`
- Purpose: static-chunked schedule regression for an increasing unsigned loop.
- Important configuration: `schedule(static, 5)`; still uses `__kmpc_for_static_init_4u`, but with a more elaborate inner dispatch structure.
- Important symbols: `workshareloop_unsigned_static_chunked`, chunk-range computation, `OMP_DISPATCH_*` blocks, and loop metadata/access-group checks.
- Dependencies: static schedule runtime ABI with chunk size, IRBuilder-generated nested control flow, and LLVM loop/access metadata.
- Integration role: validates chunked static lowering where runtime provides an initial range and IRBuilder then iterates chunk-by-chunk inside that range, preserving memory-access grouping metadata.
- Risks: the most structurally brittle test in this subset; many temporary values, select operations for zero-trip handling, and loop metadata nodes can change under innocuous IR refactors.
- Study notes: this file is the richest example of IRBuilder’s chunked static scheduling strategy, beyond the simpler one-loop forms in the other unsigned tests.

## `sources/llvm-project/clang/test/OpenMP/irbuilder_nested_openmp_parallel_empty.c`
- Purpose: IRBuilder regression for nested `#pragma omp parallel` regions, including empty bodies and captured outer variables.
- Important configuration: `-fexceptions -fcxx-exceptions`, optional PCH/debug-info run, and broad `ALL`/`IRBUILDER` check prefixes; `expected-no-diagnostics`.
- Important symbols: `nested_parallel_0`, `nested_parallel_1`, `nested_parallel_2`; generated outlined parallel functions referenced by `__kmpc_fork_call`.
- Dependencies: OpenMP parallel outlining, capture packaging into aggregate structs, nested runtime fork calls, and exception-enabled IR generation.
- Integration role: confirms that nested parallel regions are outlined correctly, that captured locals are threaded through helper structs, and that surrounding non-parallel statements remain in the parent function at the right points.
- Risks: outlined helper numbering/naming is compiler-shape dependent; comments note update-script limitations for new helper functions.
- Study notes: `nested_parallel_2` is the main behavioral specimen because it interleaves regular stores with multiple nested parallel regions, exposing control-flow placement around forks.
