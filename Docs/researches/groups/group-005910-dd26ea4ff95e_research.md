## `sources/llvm-project/clang/test/OpenMP/reverse_codegen.cpp`
- Purpose: codegen regression test for OpenMP 6.0 `#pragma omp reverse`, covering plain loops, `omp for`, `parallel for`, `collapse`, templates, class constructors, and range-based `for`.
- Important symbols/configuration: `body(...)` is a variadic placeholder sink; `S::S()` exercises global initialization plus reverse lowering in constructors; `foo1`-`foo7` and `tfoo5` cover dynamic bounds, nested/collapsed loops, outlined parallel regions, template instantiation, and range iteration. `RUN:` lines check both direct LLVM IR emission and PCH serialize/deserialize round-trip under `-fopenmp-version=60`.
- Dependencies: relies on Clang OpenMP lowering and `FileCheck`; generated IR references OpenMP runtime entry points such as `__kmpc_global_thread_num`, `__kmpc_for_static_init_*`, `__kmpc_for_static_fini`, `__kmpc_barrier`, and `__kmpc_fork_call`.
- Integration role: validates that reverse iteration is implemented by computing a forward canonical trip count, deriving a reversed induction variable, and then reconstructing the original loop value. Also checks interaction with loop collapsing and C++ range-for desugaring.
- Risks: highly brittle to IR shape changes because it matches allocas, exact arithmetic sequences, and block structure. It intentionally encodes current lowering details, so optimizer or canonicalization changes can cause churn without semantic regressions.
- Study notes: `foo1` shows general trip-count math for non-constant bounds/step; `foo3` and `foo7` show that only one loop dimension is reversed while surrounding collapsed dimensions are linearized; `foo6`/`foo7` reveal reverse lowering for range-for works over begin/end pointers and element-count arithmetic rather than source-level iterators.

## `sources/llvm-project/clang/test/OpenMP/reverse_messages.cpp`
- Purpose: semantic diagnostics test for invalid `#pragma omp reverse` usage.
- Important symbols/configuration: single `func()` contains negative cases checked with `expected-error`/`expected-warning`; build uses `-fopenmp-version=60`, `-fsyntax-only`, and `-verify`.
- Dependencies: Clang parser/sema for OpenMP directives and loop canonical-form checking.
- Integration role: guards user-facing diagnostics for malformed reverse directives, including missing `for`, unexpected stacked directives, bad loop conditions, unsupported clauses, and ignored trailing tokens.
- Risks: diagnostic wording is part of the contract here, so even harmless rephrasing breaks the test.
- Study notes: the file makes clear `omp reverse` accepts only a directly following `for` loop, rejects clauses like `sizes`, and still enforces canonical OpenMP loop-condition rules.

## `sources/llvm-project/clang/test/OpenMP/scan_ast_print.cpp`
- Purpose: AST-printing regression test for `#pragma omp scan` and `reduction(inscan, ...)` spellings in both `-fopenmp` and `-fopenmp-simd` modes.
- Important symbols/configuration: template `tmain(T argc)` tests generic instantiations; `main` checks `parallel` + `for simd` with `scan exclusive(a, argc)`. `CHECK` lines assert pretty-printed pragma text, and `RUN:` lines repeat checks after PCH round-trip.
- Dependencies: Clang AST printer, template instantiation, OpenMP parser/AST nodes.
- Integration role: ensures source-to-AST-to-printed-source preserves OpenMP scan syntax, clause order, spacing, and instantiated types.
- Risks: printer formatting changes can fail the test even when semantics are unchanged.
- Study notes: the instantiated `CHECK` blocks for `int` and `char` verify that template specialization preserves `inscan` reduction printing; the test also shows `scan` is valid inside both `omp for` and `omp parallel for`.

## `sources/llvm-project/clang/test/OpenMP/scan_codegen.cpp`
- Purpose: LLVM IR codegen test for `omp scan` lowering, including inclusive and exclusive scans and class-type reductions inside `omp simd`.
- Important symbols/configuration: `baz()` tests scalar `int a` with `reduction(inscan, + : a)` and `#pragma omp scan inclusive(a)`; `xyz()` tests array-of-class reduction `S s[2]` with constructors, destructors, `operator+`, and assignment during exclusive scan lowering. `SIMD-ONLY0-NOT: {{__kmpc|__tgt}}` enforces no runtime calls in simd-only mode.
- Dependencies: Clang OpenMP SIMD lowering, C++ object lifetime codegen, `FileCheck`. Visible ABI-relevant pieces are constructor/destructor calls and array copy/reduction loops in generated IR.
- Integration role: checks that scan lowering splits loop bodies into dispatch/input/reduce/scan/continue phases and correctly materializes private reduction state, including non-trivial object arrays.
- Risks: extremely sensitive to CFG structure and lifetime-codegen details; any change in temporary materialization, copy elision, or array destruction ordering may require updates.
- Study notes: `baz()` is the minimal scalar model of scan lowering. `xyz()` is the important stress case: exclusive scan needs a temporary copy of the original reduction object, reduction into the shared value, restoration of private state from the temporary, then structured destruction of temporaries and private arrays.

## `sources/llvm-project/clang/test/OpenMP/scan_inscan_template_nondependent.cpp`
- Purpose: regression test for a specific template-semantics bug where inscan reductions with non-dependent types inside function templates were rejected.
- Important symbols/configuration: four templates cover `parallel for`, `parallel for simd`, and `simd`, with both `exclusive(sum)` and `inclusive(sum)` forms; `instantiate()` forces `int` instantiation. `expected-no-diagnostics` is the core assertion.
- Dependencies: Clang OpenMP DSA/sema handling in dependent contexts.
- Integration role: protects template instantiation paths where the reduction variable type is fixed (`int`) even though the enclosing function is templated on `T`.
- Risks: narrow test surface; it confirms acceptance only, not AST/codegen behavior.
- Study notes: the file comment explains the bug precisely: DSA-stack population in dependent contexts. The unused template parameter is intentional and central to the regression.

## `sources/llvm-project/clang/test/OpenMP/scan_messages.cpp`
- Purpose: extensive negative-semantics test suite for `#pragma omp scan`.
- Important symbols/configuration: template `tfoobar` plus concrete `foobar` exercise diagnostics in dependent and non-dependent contexts. `RUN:` lines cover `-fopenmp`, `-fopenmp-simd`, and explicit `-fopenmp-version=60`, with high error limit to accumulate many diagnostics.
- Dependencies: Clang OpenMP parser/sema, template instantiation diagnostics, array-section analysis.
- Integration role: codifies rules that `omp scan` must appear exactly once in the enclosing loop body, cannot be an immediate substatement of `if`/`while`/`do`/`switch`/`for`, must carry exactly one of `inclusive` or `exclusive`, and must reference inscan reduction items from the parent directive.
- Risks: very coupled to exact diagnostic phrasing and to the parser’s notion of “orphaned” directives. Because both template and non-template paths are checked, wording drift can cascade into many failures.
- Study notes: this is the best file for semantic constraints. It also covers array-section edge cases like `ptr[0:]` and `ub[:]`, showing scan clause items use normal OpenMP array-section rules.

## `sources/llvm-project/clang/test/OpenMP/schedule_codegen.cpp`
- Purpose: codegen classification test for `schedule(...)` lowering across many OpenMP `for` / `for simd` combinations.
- Important symbols/configuration: `main()` enumerates static, auto, runtime, guided, dynamic, monotonic/nonmonotonic modifiers, chunked schedules, and `ordered`. `CHECK` lines focus on whether Clang emits `__kmpc_for_static_init`, `__kmpc_dispatch_init`, `__kmpc_dispatch_next`, `__kmpc_for_static_fini`, and whether `!llvm.access.group` metadata appears.
- Dependencies: OpenMP runtime ABI selection, Clang loop metadata emission, `FileCheck`.
- Integration role: verifies schedule-kind mapping to runtime entry points and metadata behavior, especially the distinction between plain `for` and `for simd`.
- Risks: somewhat opaque because it validates by side effects in emitted calls/metadata rather than source annotations; schedule enum encodings like `1073741858`/`1073741862` are especially brittle.
- Study notes: the key pattern is `for simd` usually adds `!llvm.access.group`, while plain `for` often does not; `ordered` forces dispatch-style handling even for `schedule(static)` cases that would otherwise use static-init helpers.

## `sources/llvm-project/clang/test/OpenMP/scope_ast_print.cpp`
- Purpose: AST-dump and pretty-print test for OpenMP 5.1 `#pragma omp scope`.
- Important symbols/configuration: `foo1()` checks `private(a) reduction(+:i) nowait`; template `run<T>()` checks templated `private(a) reduction(*:b)`; `template_test()` instantiates `run<double>()`. `RUN:` lines validate both `-ast-print` and `-ast-dump`, plus PCH round-trip.
- Dependencies: Clang OpenMP AST nodes, AST printer/dumper, template instantiation.
- Integration role: confirms `OMPScopeDirective`, `OMPPrivateClause`, `OMPReductionClause`, and `OMPNowaitClause` are built and printed correctly for concrete and instantiated template cases.
- Risks: as with other AST printer tests, formatting changes can break checks without semantic impact; AST dump checks also depend on node naming stability.
- Study notes: this file is primarily structural, not behavioral. It shows `omp scope` participates in template instantiation normally and that clause printing preserves source spelling and operator tokens in reduction clauses.
