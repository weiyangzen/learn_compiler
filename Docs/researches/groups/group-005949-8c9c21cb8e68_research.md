## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_collapse_codegen.cpp`
- Purpose: host-side IR regression for `#pragma omp target teams distribute parallel for collapse(2)` lowering, with fixed-size arrays, templates, and VLAs.
- Important symbols/configuration: `CK1` covers `SS<T,X,Y>::foo()` and `teams_template_struct()`. `CK2` covers templated `tmain<T,n,m>()` plus `main()`. RUN lines exercise `powerpc64le` and `i386`, PCH/non-PCH, and `-fopenmp-simd`.
- Dependencies: Clang `-cc1`, FileCheck, OpenMP runtime entrypoints like `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_for_static_init_{4,8}`, `__kmpc_fork_call`, LLVM stack/VLA intrinsics.
- Integration role: verifies combined-loop flattening, offload argument packing, host fallback stubs, and pointer-width-specific ABI differences for both static and variable extents.
- Risks: checks are tightly coupled to exact IR shape, constant trip counts (`56087`, `20`), and struct layout; any lowering refactor will churn many assertions. `-fopenmp-simd` negative checks also guard against accidentally emitting runtime/offload calls.
- Study notes: compare `CHECK1` vs `CHECK3` and `CHECK9` vs `CHECK11` for 64-bit/32-bit ABI changes; the most informative pattern is collapsed IV reconstruction back into `i/j` via division/modulo.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_collapse_messages.cpp`
- Purpose: parser/semantic diagnostic coverage for the `collapse` clause on `target teams distribute parallel for`.
- Important symbols/configuration: templated `tmain<T,S,N,ST>()` and non-template `main()` mirror many malformed cases; helpers are `foo()`, `foobool()`, forward-declared `S1`, and template parameters `N/ST`.
- Dependencies: Clang `-verify` diagnostics, C++98/C++11 modes, and `-fopenmp`/`-fopenmp-simd` runs.
- Integration role: locks down errors for missing parentheses, empty expressions, non-ICE arguments, non-positive values, duplicate `collapse` clauses, type-name misuse, bad statement shape, and insufficient nested loops relative to the requested collapse depth.
- Risks: many tests assert exact wording and note counts, so diagnostic refactors can break them without behavioral changes. One case uses plain `#pragma omp distribute collapse (S)`, so the file mixes related directive coverage.
- Study notes: the file is useful for separating parse failures from semantic failures; the “expected N for loops” notes show where loop-nest validation happens after clause parsing.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_default_messages.cpp`
- Purpose: diagnostic coverage for the `default` clause on this combined target directive.
- Important symbols/configuration: local `argc`, `foo()`, static globals `x` and namespace-local `y`; `OMP50` gates version-specific tests under `-fopenmp-version=50`.
- Dependencies: Clang `-verify`, `-fopenmp` and `-fopenmp-simd`, plus OpenMP version selection.
- Integration role: checks syntax, duplicate `default` clauses, invalid identifiers in the clause, `default(none)` capture enforcement, and version gating for `default(firstprivate)` / `default(private)`.
- Risks: version-sensitive wording is the main brittleness. Coverage is intentionally narrow and only exercises simple loop bodies.
- Study notes: `default(none)` is the key semantic case here; the later `OMP50` block is specifically about rejecting clauses recognized by newer specs when compiling as 5.0.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_defaultmap_messages.cpp`
- Purpose: versioned diagnostic test for `defaultmap` clause grammar and accepted keywords.
- Important symbols/configuration: duplicated template `tmain<T,S,N,ST>()` and `main()` cases; verify prefixes split expectations across 4.5, 5.0, 5.1, and 5.2.
- Dependencies: Clang `-verify`, OpenMP version flags, and the clause keyword sets visible in the RUN lines (`omp45`, `omp5`, `omp51`, `omp52`, `omp5x`).
- Integration role: confirms parsing and version gating for mapping kinds (`alloc/from/to/tofrom/firstprivate/none/default/present`) and categories (`scalar/aggregate/pointer/all`), including malformed missing-`:` forms.
- Risks: highly coupled to exact accepted keyword lists per version; the template and non-template halves must stay in sync manually.
- Study notes: the clearest progression is 4.5’s much narrower grammar, 5.0’s broader mapping kinds, and 5.2 adding `all` as a category.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_depend_codegen.cpp`
- Purpose: ABI/codegen regression for `depend`, `device`, `if(target:...)`, `nowait`, and `firstprivate` on `target teams distribute parallel for`.
- Important symbols/configuration: `foo(int n)` contains three target regions; helper template `TT<tx,ty>`, globals `global`/`plocal`, and FileCheck helper names `HVT0/HVT1/HVT2`, `TASK_ENTRY*`, `TT`, `ENTTY`. Runs cover host IR, target-device IR, 32/64-bit, PCH, and `-fopenmp-simd`.
- Dependencies: OpenMP runtime task/offload APIs such as `__kmpc_omp_task_alloc`, `__kmpc_omp_target_task_alloc`, `__kmpc_omp_taskwait_deps_51`, `__kmpc_omp_task_with_deps`, `__tgt_target_kernel`; host bitcode is reused for target-device compilation.
- Integration role: verifies that dependent target regions lower as tasks with captured device ids and dependence records, and that both offloaded and host-fallback paths are emitted correctly.
- Risks: very brittle to struct-size, field-order, and pointer-width changes; target-task allocation sizes and dependence record layouts are ABI-sensitive. Negative `SIMD-ONLY` checks also make this file sensitive to accidental runtime emission.
- Study notes: follow the first region for blocking dependence lowering, the second for `nowait` plus `if(target:a)` split paths, and the third for forced host execution with `if(0)`.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_depend_messages.cpp`
- Purpose: parser/semantic diagnostics for the `depend` clause on this directive across OpenMP 4.5, 5.0, and 5.1.
- Important symbols/configuration: helpers include `foobool`, forward-declared `S1`, custom `vector`, vector type `V`, `env[]`, and intentionally bad `auto arr = x`.
- Dependencies: version-specific `-verify` prefixes (`omp4`, `omp5`, `omp51`), C++11 parsing, and OpenMP array-section semantics.
- Integration role: exercises missing-paren/missing-colon forms, version-specific accepted dependence kinds (`depobj`, `inoutset`), invalid lvalues, array/pointer section rules, negative or zero section lengths, nested section misuse, and recovery from prior semantic errors.
- Risks: many lines intentionally trigger multiple diagnostics, which makes failures noisy and exact-message dependent. Some tests rely on earlier invalid declarations (`arr`) to probe recovery paths.
- Study notes: this file is strongest for understanding where Clang distinguishes “addressable lvalue” requirements from array-section shape validation.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_device_messages.cpp`
- Purpose: diagnostic coverage for the `device` clause under OpenMP 5.2.
- Important symbols/configuration: simple `main(argc, argv)` with locals `i` and `z`, plus helpers `foo()`, `foobool()`, and forward-declared `S1`.
- Dependencies: Clang `-verify`, `-fopenmp`/`-fopenmp-simd`, fixed target triple `x86_64-apple-macos10.7.0`, and OpenMP 5.2.
- Integration role: checks syntax, duplicate `device` clauses, type checking, invalid negatives, and the special accepted sentinel values `-1` and `-2`.
- Risks: exact diagnostic wording for the sentinel exceptions is part of the contract here. The `-10u` case implicitly relies on unsigned typing rather than explicit range diagnostics.
- Study notes: the file cleanly separates type errors from value-range errors; the allowed `-1/-2` cases are the main semantic edge cases.
