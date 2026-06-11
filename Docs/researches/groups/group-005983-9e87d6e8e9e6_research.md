## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_in_reduction_codegen.cpp`
- Purpose: IR/codegen regression test for `#pragma omp taskloop simd in_reduction(...)`, covering full OpenMP lowering and the `-fopenmp-simd` fallback path.
- Important setup: `main` nests two `taskgroup task_reduction(...)` regions, then emits `taskloop simd in_reduction(+:a) in_reduction(-:d)` inside `parallel`; struct `S` exercises class-type array reductions and destructor handling.
- Key symbols/checks: `CHECK1` validates runtime calls such as `__kmpc_taskgroup`, `__kmpc_taskred_init`, `__kmpc_fork_call`, `__kmpc_taskloop`, outlined task entrypoints, private-map helpers, and synthesized reduction init/combine/fini functions like `.red_init..5` / `.red_comb..8`.
- Dependencies: Clang OpenMP lowering, LLVM IR generation, FileCheck, and OpenMP runtime ABI types like `kmp_taskred_input_t`, `kmp_task_t`, task private mapping, and threadprivate cached reduction-size state.
- Integration role: Confirms semantic lowering from AST to runtime ABI for mixed scalar, VLA, and class-array `in_reduction` items, plus correct omission of runtime calls under `-fopenmp-simd` (`CHECK3`).
- Risks/study notes: This file is brittle by design because it locks exact IR shape, helper function synthesis, destructor ordering, and task-private plumbing; it is a good reference for how task reductions and `in_reduction` state are threaded through outlined taskloop code.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_in_reduction_messages.cpp`
- Purpose: Sema diagnostics test for `in_reduction` on `taskloop simd`, across OpenMP 5.1, 5.2, 6.0 and both `-fopenmp` / `-fopenmp-simd`.
- Important coverage: parser failures, missing parentheses/colons, invalid identifiers, deprecated `-` reduction operator behavior change (`omp52-warning`, `omp60-error`), mismatch with enclosing `task_reduction`, allocator warnings, duplicate appearances, and same-object-across-threads requirements.
- Key symbols: `foobar*` functions isolate operation-matching rules; `#pragma omp declare reduction(red:int:...)` exercises user-defined reductions; many helper classes (`S1`..`S6`) probe incomplete types, constness, access control, overloaded operators, threadprivate/static members, and reference/object identity.
- Dependencies: Clang’s expected-diagnostics harness and version-gated diagnostic text; no runtime/codegen.
- Integration role: Guards OpenMP clause semantic analysis for `in_reduction` specifically on `taskloop simd`, including interactions with `taskgroup task_reduction`, `parallel`, `allocate`, templates, and language mode differences.
- Risks/study notes: The file encodes many exact diagnostics and version-specific wordings, so small Sema message changes will churn it; useful as a matrix of what `in_reduction` must reject versus defer to enclosing `task_reduction`.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_lastprivate_codegen.cpp`
- Purpose: Codegen regression test for `lastprivate` on `taskloop simd`, including plain C++, lambda, blocks, templated class types, arrays, and `-fopenmp-simd` suppression.
- Important setup: templated `S<T>` and `tmain()` force class construction/destruction and aligned locals; `main()` has separate `LAMBDA`, `BLOCKS`, default, and `ARRAY` configurations.
- Key symbols/checks: verifies task allocation via `__kmpc_omp_task_alloc`, taskloop launch via `__kmpc_taskloop`, private storage layouts (`PRIVATES_*_TY`), mapping helpers, duplicate callback functions (`MAIN_DUP`, `TMAIN_DUP`) for task duplication, and destructor callbacks for class lastprivate storage.
- Dependencies: Clang OpenMP taskloop lowering, C++ lambda/block capture lowering, LLVM IR/FileCheck, and OpenMP task ABI.
- Integration role: Ensures `lastprivate` copies back the final iteration value correctly while still allocating/destroying per-task private storage for class and array items.
- Risks/study notes: The checks are ABI-shape sensitive: private layout field order, task size, destructor hookup, and copy-back control flow are all locked. Compare with `private_codegen` to study how `lastprivate` adds copy-out and duplicate-init logic absent from pure `private`.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_lastprivate_messages.cpp`
- Purpose: Sema diagnostics for `lastprivate` on `taskloop simd`, with OpenMP 4.5 vs 5.1 behavior and both runtime/full and simd-only modes.
- Important coverage: parse errors, non-variable expressions, incomplete types, const restrictions, threadprivate/static shared variables, inaccessible constructors/assignments, conflicts with `private`, and loop-iteration-variable restrictions in OMP 4.5.
- Key symbols: `S1`..`S6` model incomplete, const, private-constructor, private-assignment, and copyable cases; template `foomain` exercises the same rules in dependent contexts; `bar(S4 a[2])` covers array parameters.
- Dependencies: expected-diagnostic annotations only.
- Integration role: Defines the legality boundary for `lastprivate` items on taskloop-simd constructs, especially where object copying or writeback would be ill-formed.
- Risks/study notes: Several diagnostics depend on nuanced wording such as “const-qualified variable without mutable fields” versus general const rejection; this file is a concise map of the semantic preconditions required before lastprivate codegen can happen.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_linear_messages.cpp`
- Purpose: Sema test for `linear` clause parsing and semantics on `taskloop simd`, including OpenMP 5.2 syntax updates.
- Important coverage: uninitialized step warnings, name parsing around `:` vs `::`, integral/pointer type requirements, old `linear-modifier(list)` syntax deprecation in OMP 5.2, new `linear(list: modifier, step(...))` validation, duplicate modifiers/steps, and threadprivate rejection.
- Key symbols: `test_linear_colons()` targets parser ambiguities; `test_template` checks template-instantiated type validation; `test_warn<0>()` triggers zero-step warning; `linear_modifiers()` isolates `val/uval/ref` handling for references.
- Dependencies: version-gated diagnostics and OpenMP parser/Sema only.
- Integration role: Protects the parser and clause-builder for one of the more syntax-heavy taskloop-simd clauses, especially around OMP 5.2 migration.
- Risks/study notes: This is highly sensitive to parser recovery wording. The colon/qualified-name cases are especially useful when changing tokenization or clause parsing because they cover multiple ambiguous forms that can easily regress.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_loop_messages.cpp`
- Purpose: Canonical-loop-form diagnostics for `taskloop simd`, including integer loops, iterator loops, break/throw restrictions, and version-specific relational-condition rules.
- Important coverage: loop variable type checks, canonical init/cond/inc forms, step-direction validation, collapse with predetermined data-sharing on iteration vars, threadprivate/register/global iteration vars, C++11 range-for rejection, iterator arithmetic requirements, and structured-block control-flow restrictions.
- Key symbols: `test_iteration_spaces()`, `test_with_random_access_iterator()`, `TC<>`, `dotest_gt`, `test_loop_break()`, `test_loop_eh()`, `test_loop_firstprivate_lastprivate()`; custom iterators (`GoodIter`, `Iter0`, `Iter1`) probe canonicalization on non-integral iteration spaces.
- Dependencies: OpenMP loop canonicalization in Sema plus C++ operator resolution.
- Integration role: Serves as a broad contract for what loop shapes `taskloop simd` accepts before clause processing or codegen.
- Risks/study notes: This file mixes many independent rule families, so changes to canonical-loop analysis, iterator support, or structured-block enforcement can cause wide fallout. It is a primary reference for loop-form legality on `taskloop simd`.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_misc_messages.c`
- Purpose: C-language syntax/diagnostic coverage for miscellaneous `taskloop simd` behavior and clause handling not isolated elsewhere.
- Important coverage: directive placement errors, missing loop body, protected-scope branch violations (`goto`/`return`), duplicate `nogroup`, non-identifier trailing tokens, `collapse`, `private`, `lastprivate`, `firstprivate`, loop variable type narrowing (`__int128`), `nontemporal`, and `order(concurrent)` version gating.
- Key symbols: focused helper functions like `test_no_clause`, `test_branch_protected_scope`, `test_collapse`, `test_private`, `test_lastprivate`, `test_firstprivate`, `test_loop_messages`, `test_nontemporal`.
- Dependencies: C front-end OpenMP parsing and expected diagnostics across 4.5/5.0/5.1.
- Integration role: Complements the C++-heavy tests by pinning C parsing and clause diagnostics for the same directive.
- Risks/study notes: Because this file covers many clauses shallowly, it is useful for smoke-testing parser recovery and version gating. The `nontemporal` and `order` blocks are particularly valuable for spec-evolution checks.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_num_tasks_messages.cpp`
- Purpose: Sema test for `num_tasks(...)` clause parsing and validation on `taskloop simd`.
- Important coverage: missing parentheses, malformed expressions, duplicate `num_tasks`, non-value names, positivity requirement, and mutual exclusion with `grainsize`.
- Key symbols: templated `tmain` and `main` duplicate the same scenarios in dependent and non-dependent contexts; `foobool` and ternaries ensure arbitrary scalar expressions are accepted when well-formed.
- Dependencies: parser/Sema only.
- Integration role: Acts as a narrow contract for one taskloop partitioning clause and its interaction with other task partition controls.
- Risks/study notes: Small but high-value: if `num_tasks` parsing or clause-conflict checks change, this file should move immediately. It pairs naturally with `priority_messages` and `safelen_messages` as single-clause parser tests.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_priority_messages.cpp`
- Purpose: Sema test for `priority(...)` clause parsing and semantic validation on `taskloop simd`.
- Important coverage: malformed syntax, duplicate `priority`, non-value references, extra tokens, and non-negative integer requirement.
- Key symbols: templated `tmain` plus `main` repeat dependent/non-dependent cases; `foobool` and ternaries show accepted scalar expressions.
- Dependencies: OpenMP parser/Sema only.
- Integration role: Pins the legality of task priority metadata on `taskloop simd` without involving runtime lowering.
- Risks/study notes: Very targeted and mostly parser-oriented; because `priority(0)` is allowed while `-1` is not, this file documents the non-negative rule precisely.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_private_codegen.cpp`
- Purpose: Codegen regression test for `private(...)` on `taskloop simd`, with templates, lambdas, blocks, arrays, and simd-only suppression.
- Important setup: templated `S<T>` plus stack arrays and class objects force construction/destruction of private task copies; the default path also includes a regular `#pragma omp task` after the taskloop to ensure runtime lowering remains active in the TU.
- Key symbols/checks: verifies no original-variable capture struct is needed for `private`, task allocation sizes, private storage layouts, synthesized mapping helper for private addresses, duplicate-init callbacks for task duplication, and destructor callbacks for class privates.
- Dependencies: Clang OpenMP codegen, task ABI, LLVM IR/FileCheck, plus lambda/block lowering in conditional sections.
- Integration role: Contrasts with `lastprivate_codegen`: private items get per-task storage and mapping but no final copy-out to originals.
- Risks/study notes: The `CHECK-NOT` on capture storage is important: regressions can accidentally capture original addresses for pure-private data. This file is the clearest ABI reference for taskloop-simd private storage creation.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_private_messages.cpp`
- Purpose: Sema diagnostics for `private` on `taskloop simd`, including member expressions inside classes and templated bases.
- Important coverage: parse failures, invalid expressions, incomplete types, inaccessible constructors, threadprivate rejection, allocator warning for thread-trait memory, reference/private object identity, and data-member syntax rules (`this->a` allowed, `s.a` rejected as not current object member).
- Key symbols: `S4`, `S5`, `S6<T>`, and `S7<T>` embed pragmas inside constructors/operators to test member-name acceptance and access control; `foomain` and `main` cover free-function cases.
- Dependencies: parser/Sema only.
- Integration role: Defines what names may appear in `private` for taskloop-simd and what class semantics must hold before codegen builds private copies.
- Risks/study notes: The member-expression cases are subtle and easy to regress when refactoring data-sharing analysis. This file is the best source here for “current object member” versus arbitrary member access rules.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_reduction_codegen.cpp`
- Purpose: Codegen test for `reduction(...)` on `taskloop simd`, covering scalar, reference, VLA, array-section, threadprivate, and user-declared reduction items.
- Important setup: `S` plus `#pragma omp declare reduction(+:S:omp_out.a += omp_in.a) initializer(omp_priv = omp_orig)` exercises class reduction lowering; `main` reduces `sum`, `c[:n]`, reference `d`, and VLA `e`.
- Key symbols/checks: validates `__kmpc_taskgroup`, `__kmpc_taskred_init`, `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, synthesized reduction init/comb/fini helpers (`RED_INIT*`, `RED_COMB*`, `RED_FINI2`), and debug info entries for those helpers.
- Dependencies: Clang OpenMP reduction lowering, runtime task-reduction ABI, threadprivate cache helpers, LLVM debug metadata, and FileCheck.
- Integration role: Ensures taskloop-simd reductions are lowered to task reduction descriptors correctly, including array length/byte-size calculations and custom reduction helpers.
- Risks/study notes: This file is ABI-dense and sensitive to helper generation details. It is especially useful for studying how array-section reductions become `(base, size, init, fini, comb)` descriptors and how reference reductions collapse to pointee reductions.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_reduction_messages.cpp`
- Purpose: Sema diagnostics for `reduction` on `taskloop simd` across OpenMP 4.5/5.1/5.2/6.0, including version-specific operator acceptance.
- Important coverage: parser failures, reduction identifier validation, deprecated `-` reduction behavior, incomplete/const/threadprivate/shared items, user-defined operator accessibility, same-object-across-threads checks, duplicate appearances, addressability for task reductions (`S7` bit-field), allocator warnings, `task` modifier rejection on simd constructs, and `nogroup` incompatibility.
- Key symbols: `foobar` is a simple valid reduction; `S1`..`S7`, references `j/p/q/r`, threadprivate `h`, and templated `tmain` provide a large legality matrix.
- Dependencies: parser/Sema plus version-gated expected diagnostics.
- Integration role: Defines the semantic front door for all reduction lowering tested by `taskloop_simd_reduction_codegen.cpp`.
- Risks/study notes: This is one of the denser diagnostic files in the set. The versioned messages around `-` and `task` modifiers are especially important when updating OpenMP spec support.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_safelen_messages.cpp`
- Purpose: Sema test for `safelen(...)` clause parsing and constant-expression validation on `taskloop simd`.
- Important coverage: malformed syntax, integral constant expression enforcement, positivity requirement, duplicate `safelen`, non-value names, type-invalid constant expressions, and template-instantiated negative/zero cases via `N` and `ST`.
- Key symbols: templated `tmain<T,S,N,ST>` exercises dependent constant expressions; `main` covers non-dependent expressions and nested parse-recovery failure with `safelen(safelen(tmain(...`.
- Dependencies: parser/Sema only, with C++98 vs newer constant-expression differences reflected in expectations.
- Integration role: Pins one SIMD-specific safety clause that directly constrains vector dependence assumptions on taskloop-simd loops.
- Risks/study notes: This file is mostly about constant-expression diagnostics rather than OpenMP-specific runtime behavior. It is a good reference when modifying constant folding or clause expression classification.
