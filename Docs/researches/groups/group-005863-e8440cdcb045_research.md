## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_proc_bind_messages.cpp`
- Purpose: diagnostic regression test for `proc_bind` on `#pragma omp distribute parallel for simd`, under both `-fopenmp` and `-fopenmp-simd`, with OpenMP 5.0 vs 5.1 behavior split.
- Important configuration: `// RUN:` lines drive `clang_cc1 -verify` with prefixes `omp50` and `omp51`; 5.1 newly allows `primary`, while 5.0 only accepts `master`, `close`, `spread`.
- Important symbols: `tmain<T,S,N>` and `main` duplicate the same cases in template and non-template contexts; `foo()` is only loop body filler.
- Coverage: missing `(`, empty clause, missing `)`, invalid identifier `x`, duplicate `proc_bind` clauses, and accepted cases `proc_bind(master)` / `proc_bind(spread)`.
- Integration role: exercises parser plus clause semantic validation on a combined `target` + `teams` + `distribute parallel for simd` stack, including interaction with an enclosing `parallel proc_bind(close)`.
- Risks/study notes: highly brittle to exact diagnostic wording and version-gated accepted keywords; template duplication is deliberate because OpenMP diagnostics sometimes differ in dependent contexts.

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_reduction_messages.cpp`
- Purpose: broad negative/edge-case coverage for `reduction(...)` on `distribute parallel for simd`, across OpenMP 4.5, 5.0, 5.2, and 6.0, plus multiple C++ language modes.
- Important configuration: large `-verify` matrix checks version-specific diagnostics, including `-` reduction deprecation in 5.2 and removal from the built-in identifier list in 6.0; `-Wno-openmp-mapping` suppresses unrelated target mapping noise.
- Important symbols: helper types `S1`-`S6`, globals `a/b/ba/c/ca/f/o/h/k`, namespace alias `B::x`, `threadprivate(h)`, `tmain<T>`, `xxx`, and `foobar(int &ref)`.
- Coverage: malformed syntax, invalid identifiers, missing `:`, invalid reduction list items, incomplete types, const-qualified data, private operators/constructors, threadprivate/shared restrictions, duplicate appearances, reference aliasing that does not name the same object in all threads, and invalid overloaded assignment for reduction temporaries.
- Integration role: stress-tests Sema’s reduction rules on combined target offload/worksharing/simd directives, not just parser acceptance. It also checks that valid reference reductions like `reduction(+:ref)` are accepted.
- Risks: this file is tightly coupled to exact diagnostic counts, note locations, overload resolution text, and OpenMP-version feature tables. Small semantic changes in reduction lowering or operator eligibility will cascade here.
- Study notes: good reference for how Clang models “same object in all threads”, how threadprivate/shared storage classes block reduction use, and how OpenMP spec evolution is reflected in diagnostics.

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_safelen_messages.cpp`
- Purpose: parser/semantic diagnostics for the `safelen` clause on `distribute parallel for simd`, with some `parallel for simd` coverage in `main`.
- Important configuration: runs under `-fopenmp` and `-fopenmp-simd` for C++98/C++11; `// expected-note@* 0+{{declared here}}` supports dependent-expression note matching.
- Important symbols: `tmain<T,S,N,ST>` uses template parameters `N` and `ST` to generate positive, negative, and dependent values; `foobool`, forward-declared `S1`, and `main` mirror non-template cases.
- Coverage: missing parentheses, empty clause, non-ICE expressions, non-positive values, extra trailing tokens, duplicate `safelen` clauses, invalid type/name references, assignment expressions with standard-dependent ICE diagnostics, and malformed pragmas that no longer guard a `for` loop.
- Integration role: validates that clause checking is enforced on the combined directive stack and that ICE/positivity rules are diagnosed consistently in template and non-template code.
- Risks: dependent-value behavior and C++98 vs C++11 ICE wording are easy regression points; this file is sensitive to parser recovery because several tests intentionally leave pragmas unterminated.
- Study notes: useful for distinguishing “must be an integral constant expression” from “must be strictly positive”, and for seeing how parser recovery affects the follow-on “statement after pragma must be a for loop” diagnostic.

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_schedule_messages.cpp`
- Purpose: diagnostic coverage for `schedule(...)` on `distribute parallel for simd`.
- Important configuration: dual `-fopenmp` / `-fopenmp-simd` runs with `-verify`; no OpenMP-version split here, so it is checking a version-stable clause set.
- Important symbols: `tmain<T,S,N,ST>`, `foobool`, forward-declared `S1`, and `main`; template parameters are used to feed chunk expressions like `ST` and `N`.
- Coverage: missing `(` / `)`, empty clause, invalid kind names, invalid chunk placement (`auto,`, `runtime,3`), duplicate `schedule` clauses, non-positive chunk sizes, non-value references (`S`/`S1`), bad typed expressions (`argv[1]=2`), accepted `dynamic,1`, and accepted non-ICE runtime integer expressions.
- Integration role: checks both parser acceptance of schedule kind/modifier keywords and Sema rules for chunk expressions on the combined directive.
- Risks: the expected keyword list in diagnostics is exact and fragile; parser recovery cases are intentionally malformed enough to trigger secondary errors.
- Study notes: compare with `safelen`/`simdlen` tests here to see that `schedule` chunk values are integer expressions, not constant-expression-only clauses.

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_shared_messages.cpp`
- Purpose: diagnostic test for `shared(...)` on `distribute parallel for simd` inside `target` + `teams`.
- Important symbols: incomplete `S1`, non-trivially copyable `S2`/`S3`, constructor-restricted `S4`/`S5`, globals `a/b/ba/c/ca/f`, `threadprivate(h)` and namespace alias `B::x`, plus mirrored `tmain<T,S,N>` and `main`.
- Coverage: syntax errors, invalid list expressions, incomplete types, non-variable expressions, threadprivate variables rejected in `shared`, and conflicts with `private(i)` / `firstprivate(i)`.
- Notable diagnostics: some cases are warnings, not errors, because target-sharing of `const S2`, `const S3`, arrays `ba`/`ca`, or objects `e`/`g` is allowed syntactically but not guaranteed to map correctly due to non-trivial copyability.
- Integration role: tests data-sharing analysis plus target-mapping warnings on a combined offload/worksharing/simd directive, which is broader than a plain `shared` clause test.
- Risks: warnings depend on Clang’s “trivially copyable / guaranteed to be mapped correctly” logic; any target-mapping rule adjustment will alter this file.
- Study notes: this file is a good example of OpenMP clauses that remain semantically legal while still warning because of offload ABI/mapping concerns.

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_simdlen_messages.cpp`
- Purpose: diagnostic coverage for the `simdlen` clause on `distribute parallel for simd`.
- Important configuration: runs under `-fopenmp` and `-fopenmp-simd` in multiple C++ modes; no OpenMP-version split.
- Important symbols: `tmain<T,S,N,ST>` and `main`; `foobool` and forward-declared `S1` are used to build invalid expressions and name lookup failures.
- Coverage: missing parentheses, empty clause, non-ICE expressions, non-positive values, duplicate `simdlen` clauses, invalid identifiers/types, assignment expressions with language-mode-dependent diagnostics, accepted literal `4`, and malformed pragmas that no longer guard a `for`.
- Integration role: parallels the `safelen` tests but specifically verifies `simdlen` semantics and parser recovery on the combined directive.
- Risks: exact wording for ICE diagnostics and template-dependent positivity checking can shift; the malformed nested `simdlen(simdlen(...` case also depends on recovery strategy.
- Study notes: compare directly with the `safelen` file; structure is intentionally nearly identical so clause-specific behavior stands out.

## `sources/llvm-project/clang/test/OpenMP/distribute_private_codegen.cpp`
- Purpose: codegen regression test for `#pragma omp distribute private(...)`, especially when nested under `target` + `teams`, with explicit LLVM IR `FileCheck` coverage.
- Important configuration: tests both PowerPC64LE and i386 offload targets, normal OpenMP vs `-fopenmp-simd`, and PCH round-trips. `LAMBDA` switches between lambda-based and non-lambda host code paths. `HEADER` guard supports include-PCH reuse.
- Important symbols: template `S<T>` with constructors/destructor, template `tmain()`, `main()`, lambda captures, generated offload entry points, and runtime calls such as `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`.
- What is being checked: privatization of scalars, arrays, references, statics, and objects with constructors/destructors; per-thread outlined-function allocas; fallback host execution after failed offload; 32-bit vs 64-bit ABI differences in pointer size/alignment; absence of `__kmpc`/`__tgt` runtime calls under `-fopenmp-simd`.
- Integration role: this is ABI/binary-tooling-facing coverage, not just semantic coverage. It verifies that OpenMP lowering builds the right outlined functions, kernel argument blocks, ctor/dtor loops for private arrays of class type, and target kernel launch metadata.
- Risks: very brittle to LLVM IR formatting, helper function naming, alignment details, and lowering strategy. The autogenerated assertions comment signals these checks are maintained by tooling and should usually be regenerated, not hand-edited.
- Study notes: useful as a reference for how `private` lowers differently for POD vs class types and how offload fallback is represented in host IR.

## `sources/llvm-project/clang/test/OpenMP/distribute_private_messages.cpp`
- Purpose: diagnostic regression test for `private(...)` on plain `#pragma omp distribute`, with some nested `target`/`teams` cases to test data-sharing interactions.
- Important configuration: x86_64 Apple triple, `-verify`, both full OpenMP and simd-only parsing; malformed `allocate(...)` fragments are intentionally attached to one pragma to stress parser recovery.
- Important symbols: `S1`-`S5`, globals `a/b/ba/c/ca/f/h`, `threadprivate(h)`, `omp_default_mem_alloc`, and local reference `j`.
- Coverage: syntax errors, invalid expressions in variable lists, incomplete types, const-qualified objects/arrays, shared/static data (`S2::S2s`), private constructors, threadprivate rejection, illegal `shared` clause on `distribute`, and nested cases where `firstprivate` is rejected because the variable is predetermined private.
- Integration role: exercises plain `distribute` clause legality and how `private` interacts with enclosing `teams`, `target`, `parallel`, and `reduction` regions.
- Risks: these checks rely on precise data-sharing classification from surrounding regions; a change in predetermined-sharing rules will affect many lines at once.
- Study notes: good file for understanding that `distribute` supports a smaller clause set than combined constructs, and that references like `j` are accepted/rejected based on the referenced object’s sharing state.

## `sources/llvm-project/clang/test/OpenMP/distribute_simd_aligned_messages.cpp`
- Purpose: diagnostic coverage for `aligned(...)` on `distribute simd`, including tricky parser cases around `:` vs `::`.
- Important symbols: `struct B` with `static int ib[20]` and `constexpr bfoo()`, namespace `X::x`, globals `z`, `C1`, `C2`, templates `test_template`, `test_warn`, `foomain`, and helper types `S1`-`S5` plus `threadprivate(h)`.
- Coverage: clause syntax, nested-name-specifier ambiguity (`B::ib:B:bfoo()`), pointer/array/reference-to-pointer requirement, alignment-expression ICE/type rules, non-positive alignment values, non-power-of-two warnings, invalid non-value references, and dependent template cases.
- Important integration detail: `foomain<I,C>` is instantiated with `I = int*`, so `e` and `g` become pointers and the “valid” dependent `aligned(e, g)` case is meaningful only after instantiation.
- Risks: the file contains a `FIXME` about whether one parser diagnostic should instead treat `argc` as pointer-derived; that signals known parser ambiguity and possible future churn.
- Study notes: this is the best file in the set for learning how Clang disambiguates OpenMP clause colons from C++ scope resolution and how aligned-clause type requirements are enforced.

## `sources/llvm-project/clang/test/OpenMP/distribute_simd_ast_print.cpp`
- Purpose: AST-printer regression for `#pragma omp distribute simd`, ensuring canonical pretty-printing across OpenMP 4.5, 5.0, 5.1, and 5.2, with and without PCH, and under `-fopenmp` / `-fopenmp-simd`.
- Important configuration: multiple `FileCheck` prefixes (`CHECK`, `OMP45`, `OMP50`, `OMP51`, `OMP52`) validate version-specific printed forms. `expected-no-diagnostics` confirms this is a pure round-trip/printing test.
- Important symbols: base `struct S`, template/base-inheritance classes `S7<T>` and `S8`, template `tmain<T,N>`, static/threadprivate variables `a` and `g`, and several distribute-simd pragmas with many clause combinations.
- What is being checked: printer canonicalization of member references (`a` -> `this->a`, `T::a`, `this->S::a`), clause ordering/spacing, normalized `linear(i: step(2))`, retention or omission of version-gated clauses like `if(simd: argc)`, and `order(concurrent)` vs `order(reproducible: concurrent)` in later OpenMP versions.
- Integration role: validates the AST-to-source pretty-printer, not parser diagnostics or IR. PCH runs ensure serialization does not perturb printed OpenMP constructs.
- Risks: very brittle to formatting/canonicalization changes; even harmless printer tweaks can invalidate many checks.
- Study notes: this file is useful when tracing how Clang normalizes user-written OpenMP syntax into its canonical printed form, especially for dependent base/member references and evolving clause syntax across spec versions.
