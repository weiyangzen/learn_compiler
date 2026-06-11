## `sources/llvm-project/clang/test/OpenMP/ordered_doacross_codegen.c`
- Purpose: C codegen test for `#pragma omp for ordered(1)` with doacross dependencies, validating both legacy `depend(...)` syntax and OpenMP 5.2 `doacross(...)` spelling.
- Important configuration: `RUN` lines cover normal OpenMP lowering, `-fopenmp-enable-irbuilder`, PCH reuse, OpenMP 5.2 via `-fopenmp-version=52 -DOMP52`, and `-fopenmp-simd` negative checks (`SIMD-ONLY0-NOT: {{__kmpc|__tgt}}`).
- Important symbols: `extern int n;`, global arrays `a/b/c/d`, `foo()`, and `main()`. FileCheck anchors on `[[KMP_DIM]]`, `[[DIMS]]`, `[[GTID]]`, and runtime calls such as `__kmpc_doacross_init/post/wait/fini`.
- Dependencies: Clang cc1 OpenMP codegen, LLVM IR patterns, FileCheck, and the libomp ABI (`__kmpc_*` entry points).
- Integration role: Exercises how Clang lowers ordered-doacross metadata into runtime dimension descriptors and per-iteration counters for 1-D loops.
- Risks: Very pattern-sensitive; small IR reshaping, GTID acquisition timing, or expression canonicalization can break checks. Coverage is narrow to 1-D integer loops and specific sink distances.
- Study notes: The key behavior is the conversion from loop iteration `i` into a doacross counter array, then emitting `post` for sources and `wait` for sinks. The IRBuilder path deliberately re-fetches GTID before `post/wait`, unlike the normal path.

## `sources/llvm-project/clang/test/OpenMP/ordered_doacross_codegen.cpp`
- Purpose: C++ codegen companion to the C test, extending coverage to exceptions, nested/collapsed loops, reverse iteration, templates, and 2-D ordered dependencies.
- Important configuration: `RUN` lines cover normal and IRBuilder OpenMP lowering, PCH reuse, exceptions enabled (`-fexceptions -fcxx-exceptions`), plus `-fopenmp-simd` negative coverage.
- Important symbols: `bar()` checks `ordered(2)` setup/finalization in `parallel for` and `collapse(2)` cases; `main()` checks 1-D `depend(source/sink)` lowering with `invoke`; `main1()` checks descending-loop counter math; `TestStruct<T>` constructor checks 2-D `ordered(2)` with `depend(sink : j, i - 2)` and `depend(sink : j - 1, i)`.
- Dependencies: Same Clang/LLVM/FileCheck/libomp stack as the C test, but also C++ EH lowering because calls to `foo`, `bar`, and template methods are expected as `invoke`.
- Integration role: Verifies that ordered-doacross lowering survives C++-specific front-end features and computes counters correctly for collapsed and non-unit/non-forward iteration spaces.
- Risks: High brittleness from exception IR shape and multi-dimensional counter ordering. The template constructor also couples checks to member access lowering (`i` through `this`/references).
- Study notes: This file is useful for understanding how Clang linearizes loop coordinates into `CNT` arrays. `main1()` shows descending loops use upper-bound-relative arithmetic, while `TestStruct` shows 2-D dependence vectors stored element-by-element before `wait/post`.

## `sources/llvm-project/clang/test/OpenMP/ordered_messages.cpp`
- Purpose: Diagnostics test for `#pragma omp ordered`, covering semantic restrictions, clause parsing, OpenMP-version differences, and interaction with `simd`.
- Important configuration: `RUN` lines use `-verify`, `-ferror-limit 100`, multiple language modes, and a split verification mode for OpenMP 5.2 (`-verify=expected,omp52 -fopenmp-version=52`).
- Important symbols/configuration: Uses `expected-error`, `expected-warning`, `expected-note`, and `omp52-error` annotations as the primary oracle. Template `foo<T>()`, non-template `foo()`, and `xxx(int)` provide contexts for warnings and template-instantiation diagnostics.
- Dependencies: Clang parser/Sema for OpenMP directives, regular C++ diagnostics, `_OPENMP`/`__cplusplus` feature gating, and warning flow analysis (`-Wuninitialized`).
- Integration role: Acts as a specification-style regression suite for ordered-region nesting rules, immediate-substatement bans, clause multiplicity, dependence vector syntax, and the OpenMP 5.2 rename from `depend` to `doacross`.
- Risks: Extremely coupled to exact diagnostic wording and note placement. Some cases intentionally duplicate coverage across template and non-template forms, which increases maintenance cost when diagnostics evolve.
- Study notes: The main themes are: only one ordered directive per enclosing ordered loop body, ordered constructs cannot appear inside `simd`, `ordered(2)` requires two associated loops, and 5.2 introduces stricter `doacross(source:/sink:)` syntax including `omp_cur_iteration` forms.

## `sources/llvm-project/clang/test/OpenMP/outlined_artificial.c`
- Purpose: Debug-info test ensuring OpenMP-generated outlined/helper functions are marked `DIFlagArtificial`, while user-authored functions are not.
- Important configuration: Requires `x86-registered-target`; compiles with `-debug-info-kind=constructor -fopenmp -emit-llvm` and checks debug metadata using FileCheck.
- Important symbols: User code includes `foo_simd(int,int)` with `#pragma omp ordered simd` and `main()` with `parallel`, `single`, and `taskloop`. FileCheck looks for `!DISubprogram` entries named `__captured_stmt_debug__`, `__captured_stmt`, `main.omp_outlined_debug__`, `.omp_task_entry.`, `.omp_outlined.`, and `main.omp_outlined`.
- Dependencies: Clang debug info emission, OpenMP outlining/task lowering, LLVM metadata printing.
- Integration role: Guards debugger-facing ABI/metadata quality for compiler-synthesized OpenMP helpers, especially outlined task and captured-statement functions.
- Risks: Metadata names are implementation-shaped and can shift with outlining strategy changes. This test checks flags, not source locations or full scope structure.
- Study notes: The contrast is explicit: `foo_simd` should keep normal `DIFlagPrototyped`, while every compiler-generated OpenMP helper should be artificial.

## `sources/llvm-project/clang/test/OpenMP/parallel_ast_print.cpp`
- Purpose: AST printer and AST dump regression test for `#pragma omp parallel` syntax, especially normalization of clause spelling across templates, inheritance, reductions, OpenMP 5.1/6.0 additions, and threadprivate declarations.
- Important configuration: `RUN` lines cover `-ast-print`, PCH reuse, `-fopenmp` and `-fopenmp-simd`, plus version gates for OpenMP 5.1 (`OMP51`) and 6.0 (`OMP60`). One run uses `-ast-dump` for new 6.0 default-clause forms.
- Important symbols: `S1`, `S7<T>`, `S8`, template `S<T>` with `#pragma omp threadprivate(TS)`, global `thrp`, template `tmain`, `mainVC` under `OMP60`, and `main`.
- Dependencies: Clang AST printer/dumper, OpenMP clause parsing, template instantiation, and versioned directive features like `proc_bind(primary)`, `num_threads(strict: ...)`, `message("msg")`, `severity(...)`, `default(firstprivate: aggregate)`, and `default(private: scalar)`.
- Integration role: Ensures source-to-source style output preserves semantically normalized OpenMP clauses, qualified member references (`this->a`, `this->S7<S1>::a`), array section reductions, and new standard spellings.
- Risks: Printer formatting changes can invalidate many `CHECK` lines. The file mixes semantic coverage with pretty-print style expectations, so harmless formatting refactors may require mass updates.
- Study notes: This is primarily about canonical printed form, not runtime behavior. The interesting cases are how dependent names and base-class members are rewritten, and how OpenMP 6.0 default-clause categories appear in both AST dump and printed source.

## `sources/llvm-project/clang/test/OpenMP/parallel_codegen.cpp`
- Purpose: Large C++ IR regression test for basic `#pragma omp parallel` outlining, including VLAs, nested parallel regions, exception-aware outlined functions, debug-info wrapper functions, and IRBuilder-vs-legacy lowering differences.
- Important configuration: `RUN` lines split into `CHECK1/2` for legacy codegen, `CHECK3/4` for `-fopenmp-enable-irbuilder -DIRBUILDER`, with and without debug info. `-fopenmp-simd` runs assert no OpenMP runtime calls.
- Important symbols: Template `foo(T)`, template `tmain(T argc)` with VLA-based typedef `chunk_t`, global `int global`, `main(int,char**)`, and many synthesized outlined functions (`main.omp_outlined*`, `_Z5tmain...omp_outlined*`).
- Dependencies: Clang OpenMP lowering, LLVM IR/FileCheck, C++ EH personality routines, `__kmpc_fork_call`, debug metadata, `llvm.stacksave/stackrestore`, and TLS/VLA ABI details.
- Integration role: Validates capture passing conventions into outlined functions, especially VLA extents and arrays; also checks that IRBuilder uses a struct-packed capture path and different helper naming/order from legacy lowering.
- Risks: Extremely brittle due to autogenerated IR assertions and naming. The file already documents known IRBuilder gaps/crashes for some private/nested cases, so behavior is intentionally divergent between configurations.
- Study notes: The key comparison is legacy outlining versus IRBuilder outlining. Legacy passes captures as explicit variadic arguments to `__kmpc_fork_call`; IRBuilder often materializes a struct of captures, then unpacks it inside `..omp_par` helpers.

## `sources/llvm-project/clang/test/OpenMP/parallel_copyin_codegen.cpp`
- Purpose: IR regression test for `copyin` on `threadprivate` variables in OpenMP parallel regions, covering both non-TLS fallback mode and native TLS mode, plus lambdas, blocks, arrays of class types, and nested parallel copyin.
- Important configuration: Two major modes are exercised: `-fnoopenmp-use-tls` (`CHECK1/3/4/5`) and default TLS (`CHECK11/13/14/15/16`). Preprocessor variants enable `LAMBDA`, `BLOCKS`, `ARRAY`, and `NESTED`.
- Important symbols: Global `volatile int g` with `#pragma omp threadprivate(g)`, template `S<T>` whose constructors read `g`, template `tmain()`, `main()`, `array_func()`, and `foo()` in the nested case. FileCheck focuses on `__kmpc_threadprivate_register`, `__kmpc_threadprivate_cached`, `llvm.threadlocal.address`, barriers, array copy loops, and generated ctors/dtors.
- Dependencies: Clang OpenMP copyin lowering, C++ static/thread-local initialization, TLS ABI, libomp threadprivate runtime, block/lambda codegen, and destructors/array copy assignment.
- Integration role: Demonstrates the two implementation strategies for `threadprivate`: runtime-managed cached copies without TLS, and direct `llvm.threadlocal.address` access with TLS. It also verifies that `copyin` is followed by a barrier and that class/array objects use assignment or elementwise copy rather than raw byte copy where needed.
- Risks: Very high maintenance surface because it combines alignment-sensitive globals, constructor side effects, platform-specific section names (Darwin vs Linux), and multiple preprocessor variants. Any change in threadprivate lowering or TLS initialization order can ripple through many checks.
- Study notes: The most instructive split is runtime-managed threadprivate versus native TLS. Non-TLS mode uses `__kmpc_threadprivate_cached` and explicit master-to-worker copy decisions; TLS mode passes master thread-local addresses into outlined functions and compares them against each worker’s local TLS address before copying.
