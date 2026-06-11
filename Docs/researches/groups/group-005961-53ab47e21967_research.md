## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_lastprivate_messages.cpp`
- Purpose: negative semantic/parser test for `lastprivate` on the composite OpenMP directive `target teams distribute parallel for simd`, including OpenMP 4.0/4.5/5.1 version-specific behavior and `-fopenmp` vs `-fopenmp-simd`.
- Configuration: `// RUN:` lines drive `clang_cc1` with `-verify=expected,le45/le51`, `-Wuninitialized`, and version gating. This file is primarily about emitted diagnostics, not runtime behavior.
- Important symbols: helper types `S1`..`S6`, globals `a`, `b`, `ba`, `c`, `ca`, `f`, threadprivate `h`, namespace-threadprivate `A::x`/`B::x`, allocator handles like `omp_thread_mem_alloc`, and templates `foomain<I,C>` plus `main`.
- Coverage focus: malformed `lastprivate` syntax, non-variable expressions, incomplete types, const-qualified objects, static/shared members, threadprivate variables, conflicts with `private`/`firstprivate`, array/reference handling, constructor/assignment accessibility, and allocator diagnostics.
- Dependencies: relies on Clang OpenMP semantic rules, C++ copy/assignment accessibility, and versioned rules for `allocate` / `map` interactions. The uninitialized warning on `i` with `allocate(omp_thread_mem_alloc: i)` is part of the signal.
- Integration role: regression net for `SemaOpenMP` handling of `lastprivate` in a heavily composed directive where data-sharing and mapping semantics overlap.
- Risks: very brittle to wording or policy changes in diagnostics; template-instantiation notes and version-tagged expectations make maintenance sensitive to OpenMP spec updates.
- Study notes: this file is useful for understanding Clang’s distinction between “can be named,” “can be privatized/copied,” and “can legally appear in `lastprivate`” under composite target directives.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_linear_messages.cpp`
- Purpose: validates parsing and semantic restrictions for the `linear` clause on `target teams distribute parallel for simd`, especially that distribute-associated loops only allow loop iteration variables.
- Configuration: `// RUN:` matrix covers normal OpenMP and simd-only mode, plus OpenMP 5.2-specific expectations via `omp52`.
- Important symbols: `xxx` exercises uninitialized linear-step warnings; `test_linear_colons()` stresses colon parsing and nested-name-specifier confusion; templates `test_template`, `test_warn`, and `foomain`; classes `S1`..`S5`; threadprivate `h` and namespace alias `C::x`.
- Coverage focus: syntax errors, bad step expressions, non-integral/non-pointer linear vars, incomplete types, threadprivate bans, misuse of class/static names, and explicit rejection of non-iteration variables on distribute directives.
- Dependencies: depends on Clang’s OpenMP loop classification, C++ name lookup, and warning paths for zero or uninitialized linear steps.
- Integration role: constrains `linear` semantics for this composite directive so future changes to generic `simd`/`for` handling do not accidentally relax distribute-specific restrictions.
- Risks: diagnostic expectations combine parser and semantic failures on the same line; name lookup diagnostics like `did you mean 'B::ib'` can shift easily.
- Study notes: compared with plain `simd` tests, this file highlights that the composite directive inherits stricter distribute-loop rules, not just generic `linear` clause syntax.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_loop_messages.cpp`
- Purpose: large canonical-loop-form regression test for the associated loop(s) of `target teams distribute parallel for simd`, including iterator support, control-flow restrictions, exception handling, and clause interactions.
- Configuration: versioned `// RUN:` lines split OpenMP 4.5, 5.0, and 5.1 expectations under both `-fopenmp` and `-fopenmp-simd`, with `-fsyntax-only`, C++11, exceptions enabled, and `-Wno-openmp-mapping`.
- Important symbols: class `S`, threadprivate `sii`, `globalii`, iterator test types `Iter0`, `Iter1`, `GoodIter`, templates `TC<IT,ST>` and `dotest_gt`, and functions `test_iteration_spaces`, `test_with_random_access_iterator`, `test_with_template`, `test_loop_break`, `test_loop_eh`, `test_ordered`, `test_nowait`.
- Coverage focus: canonical init/condition/increment forms, allowed scalar and iterator induction variables, sign consistency between comparison and step, `collapse`, restrictions on `break`/`return`/`goto`/`try`/`throw`, clause conflicts on loop vars, and OpenMP-version changes like allowing `!=` and `order(concurrent)`.
- Dependencies: tightly coupled to Clang’s OpenMP canonical-loop analysis, template instantiation diagnostics, operator overloading for random-access iterators, and SIMD-region control-flow checks.
- Integration role: core semantic safety net for the loop-normalization portion of the composite directive; likely exercises multiple Sema subsystems at once.
- Risks: especially fragile because tiny front-end changes can alter overload-resolution notes, loop-step reasoning notes, or whether a form is an error vs warning.
- Study notes: this is the best file in the set for understanding how Clang models OpenMP canonical loops beyond plain integers, including the exact operator surface needed for iterator-based loops.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_map_messages.cpp`
- Purpose: negative and versioned coverage for `map` clause parsing/semantics on `target teams distribute parallel for simd`, including OpenMP 4.5/5.0/5.1/5.2 differences.
- Configuration: `// RUN:` matrix uses `-fno-openmp-extensions`, `-ferror-limit 100`, and verify prefixes `lt50`, `ge50`, `lt51`, `ge51`, `omp52` for version-gated diagnostics under both `-fopenmp` and `-fopenmp-simd`.
- Important symbols: helper classes `S1`..`S5`, threadprivate `h`, typedef `from`, template `tmain<T,I>`, locals named `to`, `tofrom`, `always` to stress keyword-vs-identifier parsing, references/pointers/array sections via `j`, `k`, `l`, `da`, and nested `target data` regions.
- Coverage focus: malformed `map(...)` syntax, invalid map types/modifiers, incomplete types, non-addressable expressions, array-section bounds, duplicate mapping and pointer-vs-section conflicts, threadprivate bans, and `delete`/`release` disallowance for this directive.
- Dependencies: relies on Clang’s map-clause parser, array-section semantics, data-mapping conflict tracking across current/enclosing constructs, and version-aware modifier acceptance (`present` in 5.1+, modifier comma rules in 5.2).
- Integration role: broad regression suite for data-mapping semantics on this composite target directive, especially interaction between target mapping rules and combined-loop constructs.
- Risks: high maintenance cost due to dense multi-error lines and spec-version branching; tests intentionally stress ambiguous tokens like `to`, `from`, `always`.
- Study notes: useful for seeing how Clang separates “map type,” “map type modifier,” and “mappable expression,” and how older OpenMP versions reject newer mapping forms.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_messages.cpp`
- Purpose: baseline diagnostics test for the directive itself: malformed directive placement, ignored trailing tokens, branch/return restrictions, `default(none)` behavior, and unsupported clauses.
- Configuration: minimal `// RUN:` coverage under `-fopenmp` and `-fopenmp-simd` with `-std=c++11` and `-Wuninitialized`.
- Important symbols: `xxx` for uninitialized-use warning, threadprivate `pvt`, `foo`, and `main` with various malformed pragmas and protected-scope control-flow cases.
- Coverage focus: directive without following loop, extra trailing tokens, illegal jumps into/out of the region, `break` inside the OpenMP loop, missing explicit data-sharing under `default(none)`, `return` from region, misplaced attributes, and rejection of `copyin`/`ordered`.
- Dependencies: uses Clang’s pragma parser, OpenMP protected-scope checks, and data-sharing diagnostics.
- Integration role: smoke-test file for common front-end failures before deeper clause-specific tests run.
- Risks: error text here is general and can move if parser recovery changes; one expected diagnostic string appears truncated (`ariable 'argc'...`), so wording changes are especially relevant.
- Study notes: this file is the quickest entry point for understanding the directive’s basic syntactic contract and region control-flow rules.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_misc_messages.c`
- Purpose: C-language coverage for miscellaneous directive and clause diagnostics not tied to C++-specific semantics.
- Configuration: `// RUN:` lines split OpenMP 4.5 vs later (`omp45`, `omp51`) under both `-fopenmp` and `-fopenmp-simd`.
- Important symbols: plain C functions testing no-clause usage, protected-scope branches, invalid trailing tokens, `collapse`, `private`, `lastprivate`, `firstprivate`, loop form, and `nontemporal`.
- Coverage focus: stray directives at file scope, non-`for` associated statements, `goto`/`return` restrictions, malformed clause syntax, `collapse` arity/value validation, nested OpenMP-in-simd rejection, `simdlen`/`safelen` consistency, and version-gated support for `nontemporal`.
- Dependencies: exercises C parser behavior, constant-expression evaluation for `collapse`, and OpenMP version gating for clause availability.
- Integration role: complements the C++ tests by ensuring the same directive’s parser/semantic rules are enforced in C translation units.
- Risks: parser-recovery heavy; many tests expect stacked warnings plus errors on one pragma, so small recovery changes can cascade.
- Study notes: use this file to isolate language-agnostic OpenMP behavior; it is especially good for clause grammar and version-support auditing.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_nowait_messages.cpp`
- Purpose: version-sensitive test for `nowait` handling on this directive, especially the grammar transition between OpenMP 5.2-and-earlier and 6.0 behavior.
- Configuration: `// RUN:` matrix targets Apple x86_64 triple and verifies two modes: `omp-52-and-earlier` and `omp-60-and-later`, under both `-fopenmp` and `-fopenmp-simd`.
- Important symbols: only `foo`, `main`, and local vars `i`, `z`; the test is parser-centric rather than type-rich.
- Coverage focus: `nowait(` with missing expression/paren, extra tokens after `nowait`, interaction with another clause (`device`), invalid expressions like assignment, ternary, and undeclared identifier `S1`.
- Dependencies: depends almost entirely on pragma parsing and OpenMP version selection, not deeper semantic analysis.
- Integration role: targeted regression guard for evolving `nowait` grammar/diagnostics on this combined directive.
- Risks: highly sensitive to parser recovery and to future OpenMP 6.x grammar adjustments; intentionally accepts older “ignored extra tokens” behavior while expecting hard errors later.
- Study notes: this file is a compact example of how Clang keeps old and new spec behavior alive in parallel via verify prefixes.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_num_teams_messages.cpp`
- Purpose: validates `num_teams` clause parsing and semantic checks on the composite directive.
- Configuration: simple C++11 `// RUN:` coverage under `-fopenmp` and `-fopenmp-simd`, with `-ferror-limit 100`.
- Important symbols: `foo`, `foobool`, forward-declared `S1`, and template `tmain<T,C>` that tests both template type/value substitution and runtime expressions.
- Coverage focus: missing parentheses, empty clause, unmatched parens, extra trailing tokens, non-integral expressions (`char *`, `double`), duplicate `num_teams`, invalid type names, and positivity checks.
- Dependencies: relies on expression-type checking, constant-value checking for negative literals, and duplicate-clause tracking.
- Integration role: narrow regression file ensuring team-count clause validation remains correct when attached to the long combined directive spelling.
- Risks: not broad, but wording for integral-type diagnostics can vary; template-related notes tie expectations to instantiation paths.
- Study notes: useful contrast with `num_threads`; both clauses share grammar shape but target different runtime quantities.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_num_threads_messages.cpp`
- Purpose: validates `num_threads` clause diagnostics for the same composite directive, including template-instantiated edge cases.
- Configuration: minimal `// RUN:` coverage under `-fopenmp` and `-fopenmp-simd` with `-Wuninitialized`.
- Important symbols: `foo`, `foobool`, forward-declared `S1`, template `tmain<T,S,N>`, and recursive-looking `num_threads(tmain<int, char, -1>(...` parse-error case in `main`.
- Coverage focus: missing/empty clause syntax, extra tokens, non-integral expressions, duplicate `num_threads`, invalid use of type names, assignment expressions inside the clause, positivity requirements, and template non-type parameter `N`.
- Dependencies: uses parser recovery, integral-type enforcement, clause-duplication logic, and template instantiation notes.
- Integration role: companion regression file to `num_teams`, but for thread-count semantics in the parallel component of the directive.
- Risks: one expected diagnostic is intentionally loose (`{{integral }}`), which suggests historical instability in exact wording; malformed nested `num_threads(` syntax may shift parse paths.
- Study notes: the file shows that positivity can be enforced on constant template arguments (`N`) while nonconstant expressions like `argc + k` are accepted syntactically.
