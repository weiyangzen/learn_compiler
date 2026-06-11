## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_lastprivate_codegen.cpp`
- Purpose: IR-level regression test for lowering `#pragma omp parallel master taskloop simd` with `lastprivate`, across full OpenMP runtime mode and `-fopenmp-simd` mode.
- Configuration is driven by many `RUN:` lines and `CHECK1/3/4/5/6/7/9/10/11/12` prefixes, covering normal code, PCH reuse, lambdas, blocks, VLA/array cases, and `linear` loop lowering.
- Key source symbols are `template<class T> struct S`, `template<typename T> T tmain()`, `main()`, `array_func`, and `loop()`. These are deliberately small harnesses that trigger class construction, array handling, aligned locals, static storage, and reference capture patterns.
- The `CHECK1` family validates runtime-based lowering: outlined functions, `__kmpc_fork_call`, `__kmpc_master`, `__kmpc_taskgroup`, `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, task-dup helpers, private mapping helpers, and destructor callbacks. It also checks copy-back for `lastprivate` values and destructor order for class/array privates.
- The `CHECK7` family validates `-fopenmp-simd` behavior, where the same source is lowered as a direct loop with local privatized temporaries rather than task-runtime calls. This contrast is the main integration point: same front-end construct, different lowering path depending on mode.
- ABI-sensitive details under test include alignment (`aligned(128)`), aggregate layout, constructor/destructor emission, block/lambda capture layout, and correct copy sizes for scalar vs class-array lastprivate state.
- Main risk: these tests are intentionally brittle to IR shape and runtime ABI details; even benign codegen refactors can require large check updates. Study note: compare `CHECK1` vs `CHECK7` first, then compare lambda/block variants to see how capture lowering feeds the same lastprivate machinery.

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_lastprivate_messages.cpp`
- Purpose: semantic and parser diagnostic coverage for the `lastprivate` clause on `parallel master taskloop simd`, under both `-fopenmp` and `-fopenmp-simd`, including OpenMP 4.5 mode.
- Important test fixtures are `S1`..`S6`, `threadprivate(h)`, static members `S2::S2s`/`S2::S2sc`, const globals/arrays, and template `foomain<I,C>`. These encode incomplete types, constness, inaccessible constructors, inaccessible assignment, and predetermined sharing rules.
- The file exercises syntax failures (`lastprivate`, empty parens, malformed lists), invalid operands (expressions instead of variables), unsupported objects (incomplete, const, threadprivate, shared statics), and allocator warnings for `omp_thread_mem_alloc`.
- Integration role: this is a front-end Sema contract test for clause validation, template instantiation diagnostics, and note locations. It complements the codegen test by proving invalid constructs are rejected before lowering.
- Dependencies are mostly Clang’s `-verify` infrastructure and OpenMP clause semantics; there is no runtime dependency beyond recognizing allocator handles and directive spelling.
- Risk: error expectations are highly coupled to exact diagnostic wording and note routing, especially in templated `foomain` and in duplicated `parallel` nesting. Study note: the most valuable patterns are predetermined-sharing conflicts, const-object restrictions, and copy/assignment accessibility checks.

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_linear_messages.cpp`
- Purpose: diagnostic coverage for the `linear` clause, including legacy modifier syntax and OpenMP 5.2 syntax changes guarded by `OMP52`.
- Core fixtures include `xxx`, `test_linear_colons`, `test_template`, `test_warn`, `foomain`, `linear_modifiers`, and supporting globals/types such as `B`, `X::x`, `threadprivate(h)`, and incomplete `S1`.
- The file checks parsing of colon-heavy syntax, modifier forms (`val`, `uval`, `ref`), step expressions, duplicate linear variables, integral/pointer type requirements, threadprivate exclusions, uninitialized step warnings, and zero-step warnings.
- A major integration role is versioned diagnostics: the same source asserts older syntax acceptance/deprecation behavior and newer OpenMP 5.2 “new syntax” requirements. That makes it a compatibility test, not just a pure error test.
- Dependencies include `-verify=expected,omp52`, allocator spelling for warning coverage, and template instantiation to ensure diagnostics survive substitution contexts.
- Risk: this file is especially parser-fragile because `linear` syntax overloads `:` for both scope resolution and clause structure. Study note: read `test_linear_colons()` first for parser ambiguities, then `foomain()`/`main()` for semantic rules, then the `OMP52` branches for migration behavior.

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_loop_messages.cpp`
- Purpose: canonical-loop and control-flow diagnostics for the associated loop(s) of `parallel master taskloop simd`, with version-split expectations for OpenMP 4.x vs 5.x.
- Important symbols are `test_iteration_spaces`, iterator classes `Iter0`, `Iter1`, `GoodIter`, templates `TC` and `dotest_gt`, plus EH/control-flow tests `test_loop_break`, `test_loop_eh`, and `test_loop_firstprivate_lastprivate`.
- The file covers canonical init/condition/increment forms, step direction consistency, integer vs iterator loop variables, pointer iteration, collapse handling, range-for rejection, threadprivate/firstprivate conflicts on iteration variables, and restrictions on `break`, `return`, `try`, and `throw` inside the combined region.
- The iterator section is especially important: it validates Clang’s random-access-iterator support for OpenMP canonical loops, including required operators for distance/step computation and failure modes when those operators are missing or mismatched.
- Integration role: this is a broad Sema test for the loop canonicalization layer that feeds later OpenMP lowering. If these rules regress, both diagnostics and codegen legality would drift.
- Risks are diagnostic brittleness and subtle version differences, especially around accepted loop conditions like `!=`. Study note: split the file mentally into four blocks: scalar loops, iterator loops, template-instantiated direction checks, and control-flow/EH restrictions.

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_misc_messages.c`
- Purpose: C-mode miscellaneous parser/Sema coverage for the combined directive, including clause parsing, clause multiplicity, branch protection, clause availability by OpenMP version, and generic loop-shape diagnostics.
- Key functions are `test_no_clause`, `test_branch_protected_scope`, `test_invalid_clause`, `test_non_identifiers`, `test_collapse`, `test_private`, `test_lastprivate`, `test_firstprivate`, `test_loop_messages`, and `test_nontemporal`.
- The file validates baseline directive placement rules, “statement must be a for loop” enforcement, illegal gotos/returns across the protected region, malformed clause syntax, duplicate `nogroup`, unexpected `in_reduction`, and C-specific loop-variable diagnostics.
- `test_nontemporal` is the main versioned feature gate: it is rejected in OpenMP 4.5 expectations and parsed/validated in 5.1 expectations, including duplication/conflict checks.
- Integration role: this file broadens coverage beyond C++-only tests and ensures the shared directive parser and C Sema behavior remain consistent.
- Risk: because it mixes many unrelated clause families in one file, failures can be noisy and harder to localize. Study note: the version-split `omp45`/`omp51` expectations around `nontemporal` are the highest-signal part.

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_num_tasks_messages.cpp`
- Purpose: focused diagnostic test for the `num_tasks` clause on `parallel master taskloop simd`.
- Important symbols are `foo`, `foobool`, forward-declared `S1`, templated `tmain`, and `main`; both template and non-template contexts are exercised.
- The test checks missing/empty parentheses, malformed expressions, duplicate `num_tasks`, non-value names, stray trailing tokens, positivity requirements (`> 0`), and mutual exclusivity with `grainsize`.
- Integration role: this isolates one clause’s parser and semantic contract so regressions are easy to attribute, unlike the broader “misc” files.
- Dependencies are limited to Clang `-verify`, OpenMP clause semantics, and template instantiation notes. No runtime behavior is involved.
- Risk is low but the diagnostic surface is narrow and wording-sensitive. Study note: the most relevant rule encoded here is that `num_tasks` must be a strictly positive integer expression and cannot coexist with `grainsize`.

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_priority_messages.cpp`
- Purpose: focused diagnostic coverage for the `priority` clause on `parallel master taskloop simd`.
- Structure mirrors the `num_tasks` test: `foo`, `foobool`, `S1`, templated `tmain`, and `main`, with both template and non-template instantiations.
- It validates missing/empty parentheses, malformed expressions, duplicate `priority`, names that are not values, extra trailing tokens, and value constraints. Unlike `num_tasks`, `priority(0)` is accepted while negative values are rejected.
- Integration role: this is a clause-specific Sema contract test for task-priority parsing and integer-value validation before lowering.
- Dependencies are just `-verify` and OpenMP clause parsing; there is no codegen or runtime coverage here.
- Main study note: compare directly with the `num_tasks` file. They share parser structure, but the semantic range differs: `priority` allows zero, `num_tasks` does not.
