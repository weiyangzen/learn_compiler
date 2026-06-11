## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_lastprivate_codegen.cpp`
- Purpose: codegen regression for `#pragma omp parallel master taskloop lastprivate(...)`, covering scalar, array, class, VLA, loop-index, lambda, and Blocks cases, plus `-fopenmp-simd` no-runtime fallback.
- Important symbols/config: template `S<T>`, `tmain<T>()`, `main()`, `array_func`, `loop`; macro modes `LAMBDA`, `BLOCKS`, `ARRAY`, `LOOP`; many `RUN:` lines also verify PCH reuse and Darwin x86_64 IR shape.
- Dependencies: Clang OpenMP lowering, LLVM IR intrinsics (`llvm.memcpy`, `llvm.memset`, `llvm.experimental.noalias.scope.decl`), and libomp entrypoints such as `__kmpc_fork_call`, `__kmpc_master`, `__kmpc_taskgroup`, `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, `__kmpc_end_master`.
- Integration role: checks that taskloop lowering builds capture structs, allocates task objects with private storage, emits `.omp_task_privates_map`, `.omp_task_entry`, `.omp_task_dup`, destructor helpers, and performs lastprivate copy-back only on the logical-last task chunk.
- Risks: highly brittle to IR naming/layout, task struct packing, alignment, or metadata changes; duplicate entries in `lastprivate(...)` intentionally stress canonicalization and could be easy to regress.
- Study notes: compare normal vs template instantiations to see alignment-sensitive private layout; the `lastprivate` path differs from `private` by mapping private addresses plus end-of-task copy-out guarded by `DOTLITER`; `-fopenmp-simd` runs assert that no `__kmpc`/`__tgt` calls are emitted.

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_lastprivate_messages.cpp`
- Purpose: semantic/parser diagnostics for `lastprivate` on `parallel master taskloop` across OpenMP 4.5/5.0 and `-fopenmp-simd`.
- Important symbols/config: helper classes `S1`..`S6`, threadprivate globals `h` and `A::x`, template `foomain`, and tests for `allocate(...)`, `conditional:` syntax, references, arrays, static members, and template instantiation notes.
- Dependencies: Clang Sema OpenMP clause validation, C++ access control/copyability rules, and versioned `-verify=expected,omp45/omp50` annotations.
- Integration role: locks down front-end diagnostics for malformed clause syntax, non-variables, incomplete types, const restrictions, threadprivate rejection, private/shared conflicts, constructor/assignment accessibility, and allocator warnings.
- Risks: diagnostic wording is exact-match sensitive; OpenMP spec evolution can invalidate expectations, especially around clause modifiers and allocator behavior.
- Study notes: this file is useful for understanding how `lastprivate` requires a copy-assignable/copy-constructible value path, and how OpenMP data-sharing analysis composes across nested `parallel` directives.

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_loop_messages.cpp`
- Purpose: canonical-loop and control-flow diagnostics for the loop associated with `parallel master taskloop`, including iterator-based C++ loops and template-dependent step analysis.
- Important symbols/config: `test_iteration_spaces`, `test_with_random_access_iterator`, `TC<IT, ST>`, `dotest_gt`, `test_loop_break`, `test_loop_eh`, `test_loop_firstprivate_lastprivate`; custom iterator types `Iter0`, `Iter1`, `GoodIter`.
- Dependencies: OpenMP canonical loop form analysis, C++ overload resolution for iterator arithmetic, version-specific condition rules (`!=` allowed from newer OpenMP), and exception/control-flow restrictions inside OpenMP regions.
- Integration role: validates that the parser/Sema recognizes legal integer, pointer, and random-access-iterator loops, rejects malformed init/cond/increment clauses, and enforces region restrictions on `break`, `return`, and EH.
- Risks: dense overload-note expectations make this file fragile under unrelated C++ diagnostic improvements; template instantiation cases are especially easy to perturb.
- Study notes: the iterator sections show exactly what Clang needs to compute trip counts (`operator-`, ordered comparisons, directional step consistency); the template sections demonstrate that step-sign reasoning is done after substitution, not purely syntactically.

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_misc_messages.c`
- Purpose: C-mode coverage for basic directive placement, statement form, branch-scope restrictions, generic clause validation, collapse parsing, and simple `private`/`lastprivate`/`firstprivate` syntax.
- Important symbols/config: small helpers `xxx`, `test_no_clause`, `test_branch_protected_scope`, `test_invalid_clause`, `test_non_identifiers`, `test_collapse`, and clause-specific mini-tests.
- Dependencies: C front-end OpenMP parsing, `-verify` expected diagnostics, and general OpenMP structured-block rules.
- Integration role: catches parser regressions that are not C++-specific, especially malformed pragmas, extra token handling, invalid labels/gotos across OpenMP regions, and clause arity/value checks like `collapse(n)`.
- Risks: because many tests intentionally stack syntax errors, small parser recovery changes can shift downstream diagnostics.
- Study notes: this file is a good minimal map of directive-level grammar checks before richer C++ semantic rules appear in the `.cpp` companions.

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_num_tasks_messages.cpp`
- Purpose: diagnostics for the `num_tasks(...)` clause on `parallel master taskloop`.
- Important symbols/config: templated `tmain`, `main`, helper `foobool`, forward-declared `S1`; tests cover missing parentheses, empty expressions, extra tokens, non-values, duplicate clauses, zero/negative values, and `grainsize` incompatibility.
- Dependencies: OpenMP clause parser/Sema and `-verify`; both `-fopenmp` and `-fopenmp-simd` are exercised.
- Integration role: fixes expected behavior for a scheduler-shaping clause that must parse as a strictly positive integer expression and must not coexist with `grainsize`.
- Risks: mutual-exclusion wording and positivity rules are policy-sensitive; parser recovery around malformed expressions can change warning placement.
- Study notes: compare this with `priority` and other clause-only message tests; they follow the same template to isolate per-clause semantic rules.

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_priority_messages.cpp`
- Purpose: diagnostics for `priority(...)` on `parallel master taskloop`.
- Important symbols/config: same structure as the `num_tasks` test, but clause semantics differ: `priority(0)` is accepted, `priority(-1)` is rejected, and duplicates are disallowed.
- Dependencies: OpenMP clause parsing/Sema, template instantiation notes, and `-verify` on both full OpenMP and SIMD-only modes.
- Integration role: asserts that `priority` accepts any non-negative integer expression, rejects malformed syntax/non-values, and produces stable diagnostics for duplicates and bad expressions.
- Risks: this file’s similarity to the `num_tasks` test means copy-edit regressions are possible if clause-specific positivity rules diverge.
- Study notes: the main thing to remember is the semantic contrast with `num_tasks`: `priority` is non-negative, while `num_tasks` must be strictly positive.

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_private_codegen.cpp`
- Purpose: IR regression coverage for `private(...)` lowering on `parallel master taskloop`, including scalar/class/array cases, lambdas, Blocks, templates, and SIMD-only no-runtime mode.
- Important symbols/config: template `S<T>`, `tmain<T>()`, `main()`, macro modes `LAMBDA`, `BLOCKS`, `ARRAY`; FileCheck patterns focus on task/private struct layouts, constructor/destructor emission, `.omp_task_privates_map`, `.omp_task_entry`, and duplication helpers.
- Dependencies: Clang OpenMP codegen, LLVM IR intrinsics, and libomp APIs such as `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, `__kmpc_master`; uses Darwin x86_64 target and PCH runs.
- Integration role: verifies that `private` variables are not captured from originals, that task-private storage is default-initialized when needed, and that class-type privates get proper ctor/dtor support across duplicated task chunks.
- Risks: very sensitive to task struct ABI/layout, helper naming, and ctor/dtor strategy; comments explicitly assert absence of some capture/destructor patterns, so refactors can fail negatively.
- Study notes: contrast with the `lastprivate` codegen test: `private` maps only private storage into the task body and lacks final copy-back to original variables; the checks around lambda/block captures show privatization through closure objects rather than globals.

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_private_messages.cpp`
- Purpose: parser and semantic diagnostics for `private(...)` on `parallel master taskloop`, including member expressions, base-class members, templates, threadprivate variables, and allocator warnings.
- Important symbols/config: classes `S1`..`S7`, especially constructors/operators that trigger access-control failures; threadprivate globals `h` and `A::x`; template `foomain`; member tests use `private(a)`, `private(this->a)`, `private(T::a)`, and intentionally invalid `private(s.a)`.
- Dependencies: OpenMP clause analysis, C++ member-access rules, access control, template instantiation diagnostics, and `allocate(omp_thread_mem_alloc: ...)` warning paths.
- Integration role: ensures `private` accepts valid variables/current-class members, rejects arbitrary member expressions and incomplete/threadprivate entities, and respects constructor accessibility for private copies.
- Risks: nuanced C++ lookup and “data member of current class” rules make this easy to break during Sema cleanup; template/member diagnostics may shift with language-mode changes.
- Study notes: this is the best file here for understanding how OpenMP privatization interacts with C++ object models, especially `this->member` versus `other.member`.

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_reduction_codegen.cpp`
- Purpose: codegen regression for task-based `reduction(...)` on `parallel master taskloop`, including scalar, array-section, reference, VLA-backed, and user-declared reduction types.
- Important symbols/config: struct `S`, `#pragma omp declare reduction(+:S:...) initializer(...)`, threadprivate global `a`, local arrays `c[:n]` and `e`, reference `float &d = g`; FileCheck targets PowerPC64LE with debug info enabled.
- Dependencies: libomp task reduction runtime (`__kmpc_taskred_init`, `__kmpc_task_reduction_get_th_data`, `__kmpc_threadprivate_cached`), generated reduction init/combine/fini helpers, and LLVM debug metadata.
- Integration role: validates end-to-end lowering of task reductions for `parallel master taskloop`: building `kmp_taskred_input_t` arrays, initializing per-reduction descriptors, allocating the taskloop task, and accessing thread-local reduction storage in the task body.
- Risks: this is ABI-sensitive and target-sensitive; task reduction descriptors, array-section size math, and debug-info symbol names are all common regression points.
- Study notes: the array-section checks are especially instructive because they show how Clang computes reduction buffer extents from base/end pointers; the repeated `__kmpc_task_reduction_get_th_data` calls show the runtime contract for per-task reduction access.

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_reduction_messages.cpp`
- Purpose: exhaustive diagnostics for `reduction(...)` on `parallel master taskloop` across OpenMP 4.5, 5.0, 5.2, and 6.0, plus `-fopenmp-simd`.
- Important symbols/config: helper classes `S1`..`S7`, declared/static/threadprivate variables, references `j/p/r/q`, template `tmain`, and tests for builtin operators, declared reductions, array/array-section legality, duplicate clauses, `nogroup`, `task` modifier syntax, and allocator warnings.
- Dependencies: versioned `-verify=expected,omp45/omp50/omp52/omp60`, OpenMP reduction semantic rules, C++ operator lookup/access control, and task-based reduction restrictions.
- Integration role: anchors front-end behavior for malformed reduction syntax, invalid identifiers, non-addressable items, const/shared/threadprivate exclusions, operator availability, same-object-in-all-threads requirements, and version-specific deprecation or grammar differences.
- Risks: this file is exceptionally diagnostic-fragile because it mixes parser recovery, version branching, template instantiation, and overloaded operator notes; OpenMP 6.0 operator-set changes already require split expectations.
- Study notes: use this file to distinguish generic reduction rules from task-specific ones: task reductions additionally forbid `nogroup` combinations and rely heavily on “same referenced object in all threads” analysis for references and privatized variables.
