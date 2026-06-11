## `sources/llvm-project/clang/test/OpenMP/parallel_sections_default_messages.cpp`
- Purpose: `-verify` test for `#pragma omp parallel sections default(...)` parsing and semantic checks across OpenMP 5.0 and 5.1 (`OMP51` macro gates `default(private)` coverage), under both `-fopenmp` and `-fopenmp-simd`.
- Important coverage: malformed clause syntax, duplicate `default` clauses, accepted keywords (`none/shared/private/firstprivate`), and `default(none)` data-sharing enforcement for `argc` in nested `parallel sections`.
- Integration/risk/study: exercises Clang Sema diagnostic wording and version-gated clause support; brittle to spec wording changes and nesting rules. Study with other `default`-clause tests to see how outer-region defaults propagate into nested constructs.

## `sources/llvm-project/clang/test/OpenMP/parallel_sections_firstprivate_messages.cpp`
- Purpose: broad diagnostic matrix for `firstprivate` on `parallel sections`, including parse errors, type validity, copy-construction requirements, threadprivate rejection, and interactions with `allocate`, `lastprivate`, nested `parallel`, and templates.
- Important symbols/config: helper types `S1`-`S6` encode incomplete types, private copy ctors, const objects, and assignability; `h`/`A::x` are `threadprivate`; `foomain<I,C>` forces template-instantiation diagnostics; `omp_default_mem_alloc` is used to validate malformed `allocate(...)`.
- Integration/risk/study: this is a high-coverage Sema regression test for data-sharing analysis and constructor accessibility. Risks are diagnostic churn and spec changes around clause composition; study which cases are expected OK (`ba`, `ca`, `da`, static members, references) versus intentionally rejected.

## `sources/llvm-project/clang/test/OpenMP/parallel_sections_if_messages.cpp`
- Purpose: verifies `if` clause parsing/semantics on `parallel sections` for OpenMP 4.5 and later, including directive-name modifiers introduced for `if(parallel: ...)`.
- Important coverage: missing/extra parentheses, extra trailing tokens, duplicate `if` clauses, type/value errors (`S1`, `S`), malformed assignments/expressions, and modifier rules forbidding `for:` while allowing at most one `parallel:` form.
- Integration/risk/study: ties parser recovery to versioned OpenMP grammar and to warning emission on ignored tokens. Useful for understanding how generic clause-expression parsing and modifier-specific validation are layered.

## `sources/llvm-project/clang/test/OpenMP/parallel_sections_lastprivate_messages.cpp`
- Purpose: diagnostic coverage for `lastprivate` on `parallel sections` across OpenMP 4.5 and 5.1, including 5.1 `conditional:` modifier parsing and const/copy-assignment restrictions.
- Important symbols/config: class set `S1`-`S6` models incomplete types, inaccessible constructors, private assignment, mutable fields, and const objects; `omp51` vs `omp45` expected tags separate version behavior; `h`/`A::x` are `threadprivate`.
- Integration/risk/study: exercises Sema checks that differ from `firstprivate`, especially assignability and const qualification. Watch for version-sensitive diagnostics around `conditional:` and for tests that depend on exact C++ access-control notes.

## `sources/llvm-project/clang/test/OpenMP/parallel_sections_messages.cpp`
- Purpose: general structure/statement diagnostics for `parallel sections` in C++11, rather than clause-specific coverage.
- Important coverage: unexpected top-level directive usage, ignored trailing tokens, section body requirements, label/goto scope protection, invalid `break`/`continue`/`return` inside OpenMP regions, and `default(none)` enforcement.
- Integration/risk/study: validates region formation and control-flow restrictions in Sema, not just pragma parsing. Good file to study when mapping how `parallel sections` creates a protected scope and a nested `section` subregion.

## `sources/llvm-project/clang/test/OpenMP/parallel_sections_misc_messages.c`
- Purpose: C-language counterpart for basic `parallel sections` diagnostics, focused on compound-statement requirements, section enclosure rules, control-flow protection, and a few clause parse cases.
- Important coverage: bare/extra-token directives, non-compound statement rejection, missing `section` wrappers around statements, illegal gotos/returns across region boundaries, invalid `nowait` on `omp section`, and syntax handling for `private/firstprivate/lastprivate`.
- Integration/risk/study: complements the C++ tests with C parser/Sema behavior and ensures equivalent diagnostics in the C frontend path. Useful for comparing statement enforcement between `parallel sections` and standalone `sections`.

## `sources/llvm-project/clang/test/OpenMP/parallel_sections_num_threads_messages.cpp`
- Purpose: verifies `num_threads(...)` parsing and semantic validation on `parallel sections`, including template-instantiated constant validation.
- Important coverage: missing expressions/parentheses, extra tokens, non-integral expressions from `argv`, duplicate `num_threads` clauses, undeclared-type/value misuse, and strictly-positive integer enforcement including template parameter `N`.
- Integration/risk/study: ties clause expression typing and constant-evaluation diagnostics into OpenMP Sema. Study the distinction between parse recovery errors and semantic positivity/type errors.

## `sources/llvm-project/clang/test/OpenMP/parallel_sections_private_messages.cpp`
- Purpose: comprehensive `private`-clause diagnostics for `parallel sections`, plus member-data cases inside constructors/operators and template classes.
- Important symbols/config: `S4`-`S7` test acceptance of `a`, `this->a`, and rejection of `s.a`/`s.T::a`; `S1` and `a` test incomplete types; `h`/`B::x` test `threadprivate`; malformed `allocate(...)` is reused as parser stress.
- Integration/risk/study: important for Clang’s handling of data members of the current object versus arbitrary member expressions, and for interaction with nested `parallel` scopes and references. This file is a good entry point for current-class member name resolution in OpenMP clauses.

## `sources/llvm-project/clang/test/OpenMP/parallel_sections_proc_bind_messages.cpp`
- Purpose: targeted test for `proc_bind(...)` on `parallel sections`, covering OpenMP 5.0 versus 5.1 accepted enumerators.
- Important coverage: syntax failures, duplicate clauses, invalid identifiers, and version-gated acceptance of `primary` only in 5.1 while 5.0 allows `master/close/spread`.
- Integration/risk/study: small but version-sensitive parser/Sema test; fragile if OpenMP enum spellings or compatibility aliases change. Study alongside other `proc_bind` tests to confirm shared clause tables.

## `sources/llvm-project/clang/test/OpenMP/parallel_sections_reduction_messages.cpp`
- Purpose: large Sema regression suite for `reduction` on `parallel sections`, spanning OpenMP 4.5/5.1/5.2/6.0 and C++98/C++11 modes.
- Important symbols/config: `S1`-`S6`, globals, references, arrays, and `threadprivate` vars model incomplete types, constness, overloaded operators, inaccessible members, reference aliasing, and assignment failures; version-tagged expectations cover deprecated `-` and allowed reduction identifiers by spec version.
- Integration/risk/study: this is core coverage for reduction clause parsing, operator lookup, data-sharing consistency, reference/object identity, and version drift. High brittleness due to exact diagnostics and evolving OpenMP reduction rules; study by separating parser errors, type/operator validity, and cross-thread object-identity rules.

## `sources/llvm-project/clang/test/OpenMP/parallel_sections_reduction_task_codegen.cpp`
- Purpose: codegen test for `parallel sections reduction(task, +: ...)` with a task using `in_reduction`, verified at LLVM IR level and under PCH inclusion.
- Important symbols/config: `main` reduces both scalar `argc` and array section `argv[0:10][0:argc]`; `CHECK1` asserts runtime calls like `__kmpc_taskred_modifier_init`, task allocation/entry helpers, reduction combiner/init functions, VLA-sized array-section handling, and final `__kmpc_reduce_nowait`.
- Integration/risk/study: this connects Clang OpenMP lowering to libomp task-reduction ABI, including private mappings and combiner generation for scalar plus array-section reductions. Highest risk is IR-shape churn from codegen refactors or runtime ABI adjustments; study the outlined function, helper reducers, and task entry in order.

## `sources/llvm-project/clang/test/OpenMP/parallel_sections_shared_messages.cpp`
- Purpose: semantic/parsing test for `shared(...)` on `parallel sections`.
- Important coverage: clause syntax failures, acceptance of scalars/arrays/objects, rejection of type names and expressions, `threadprivate` prohibition, and conflicts with `private`/`firstprivate` across nested `parallel sections`.
- Integration/risk/study: lightweight Sema coverage for shared data-sharing classification and conflict detection. Useful as the `parallel sections` analogue of the similar `parallel shared` test below.

## `sources/llvm-project/clang/test/OpenMP/parallel_severity_messages.cpp`
- Purpose: OpenMP 6.0 parser/Sema test for the newer `severity(fatal|warning)` clause on `parallel`.
- Important coverage: correct forms, missing/empty/unterminated clauses, invalid keywords/macros/template parameters, duplicate `severity` clauses, coexistence with `num_threads`, and ignored extra tokens after pragma parsing.
- Integration/risk/study: this is a forward-looking clause-table regression test rather than a `parallel sections` test. Main risk is spec churn for OpenMP 6.0 wording or clause availability; study it as a minimal template for adding new enum-like clause diagnostics.

## `sources/llvm-project/clang/test/OpenMP/parallel_shared_messages.cpp`
- Purpose: older/general `#pragma omp parallel shared(...)` diagnostic test, analogous to `parallel_sections_shared_messages.cpp` but for plain `parallel`.
- Important coverage: parse failures, valid/invalid shared operands, `threadprivate` rejection, conflicts with `private` and `firstprivate`, and nested `parallel` propagation with references.
- Integration/risk/study: provides baseline shared-clause behavior for plain `parallel`, useful when comparing clause semantics reused by `parallel sections`. Formatting is older/minimal, so failures here often indicate shared data-sharing logic regressions rather than region-specific ones.

## `sources/llvm-project/clang/test/OpenMP/predefined_macro.c`
- Purpose: verifies `_OPENMP` predefined macro behavior with and without `-fopenmp`, including `-fopenmp-simd`.
- Important symbols/config: `FOPENMP` controls which branch is compiled; expected `_OPENMP` value is `202011`; `expected-no-diagnostics` means the preprocessor contract itself is the test.
- Integration/risk/study: this is a frontend configuration test, not Sema. Any spec-version bump or policy change to define `_OPENMP` under `-fopenmp-simd` would require updating these expectations.

## `sources/llvm-project/clang/test/OpenMP/recovery-crash.cpp`
- Purpose: crash-recovery regression test ensuring `-frecovery-ast` survives an invalid `device(undef())` expression in `target update`.
- Important coverage: single undeclared-identifier diagnostic in an OpenMP clause under recovery mode; no semantic complexity beyond parser/AST resilience.
- Integration/risk/study: protects against frontend crashes after clause-expression failure. Study only if touching error recovery in OpenMP clause parsing or target-update Sema.

## `sources/llvm-project/clang/test/OpenMP/reduction_complex.c`
- Purpose: target-device codegen test for reduction on `_Complex float` inside `target teams loop reduction(+:sum)` for NVPTX and SPIR-V device compilation.
- Important symbols/config: host/device two-stage `-fopenmp-cuda-mode` setup, `bind(parallel)`, `order(concurrent)`, `collapse(2)`, `lastprivate(j)`, and `map(tofrom:sum)`; `CHECK` validates generated `_omp_reduction_shuffle_and_reduce_func` using warp shuffle and complex-value lane exchange.
- Integration/risk/study: exercises device-side OpenMP reduction lowering for complex scalars and GPU warp-level combine mechanics. High ABI/codegen sensitivity: target runtime hooks, shuffle patterns, or complex-layout lowering changes will break it quickly.
