## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_in_reduction_codegen.cpp`
- Purpose: LLVM IR regression for `#pragma omp master taskloop simd in_reduction(...)` nested inside `taskgroup task_reduction(...)`, with both full OpenMP lowering (`CHECK1`) and `-fopenmp-simd` fallback (`CHECK3`), plus PCH coverage.
- Important symbols: `S` exercises class construction/copy/destruction and overloaded `operator+`; `main` builds nested taskgroups over scalar, float, fixed array, and VLA reductions; generated helpers `.red_init*`, `.red_comb*`, `.red_fini.`, `main.omp_outlined`, `.omp_task_entry.`, and `.omp_task_privates_map.` are the main lowering targets.
- Dependencies/configuration: relies on `__kmpc_taskgroup`, `__kmpc_taskred_init`, `__kmpc_fork_call`, `__kmpc_taskloop`, `__kmpc_task_reduction_get_th_data`, `__kmpc_threadprivate_cached`, and LLVM stack/save restore intrinsics; `CHECK3` asserts those runtime calls disappear under `-fopenmp-simd`.
- Integration role: validates that Clang wires outer `task_reduction` descriptors into the outlined master region and taskloop task, including special handling for class arrays and VLA element counts.
- Risks/study notes: highly ABI-sensitive and brittle by design because it matches task struct sizes, field ordering, helper emission, and destructor loops; useful for studying how task reductions are represented as `kmp_taskred_input_t` arrays and how `simd`-only mode degrades to a plain loop.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_in_reduction_messages.cpp`
- Purpose: semantic/diagnostic coverage for `in_reduction` on `master taskloop simd` across OpenMP 5.1, 5.2, and 6.0, under both `-fopenmp` and `-fopenmp-simd`.
- Important symbols: `foobar*` target operation-matching rules against surrounding `taskgroup task_reduction`; `declare reduction(red:int:...)` checks user-defined reductions; `tmain<T>` and `main` expand many parser, typing, sharing, constness, threadprivate, allocator, and duplicate-variable cases.
- Dependencies/configuration: `-verify` with version-specific prefixes (`omp51`, `omp52`, `omp60`) encodes spec drift, especially deprecation/removal of `-` reduction and error text changes.
- Integration role: exercises parser, Sema reduction lookup, object-identity checks across threads, interaction with `taskgroup task_reduction`, and allocator warnings on this directive form.
- Risks/study notes: expected messages are intentionally granular and version-coupled, so wording changes in diagnostics or OpenMP version gating will break the test; good file for mapping what `in_reduction` reuses from ordinary reduction rules versus task-specific matching rules.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_lastprivate_codegen.cpp`
- Purpose: codegen regression for `lastprivate` on `master taskloop simd`, including plain functions, templates, lambdas, blocks, array sections, and `-fopenmp-simd` fallback.
- Important symbols: template `S<T>` gives non-trivial ctor/dtor behavior; `tmain<T>` and `main` create scalar, array, and class lastprivate variables; helper checks cover task allocation, private storage layout, mapping callbacks, duplication callbacks, and destructor functions.
- Dependencies/configuration: full OpenMP mode expects `__kmpc_omp_task_alloc`/`__kmpc_taskloop`; `SIMD-ONLY0` asserts runtime-free lowering; `LAMBDA`, `BLOCKS`, and `ARRAY` macros split specialized subcases.
- Integration role: verifies that taskloop tasks carry private copies, that the last-iteration winner copies data back to originals, and that non-trivial class arrays get constructed/destructed correctly.
- Risks/study notes: this test is very sensitive to task-private layout and helper signature changes; useful for understanding how Clang separates “private task storage” from “copy back on last iteration” for compound `lastprivate` items.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_lastprivate_messages.cpp`
- Purpose: diagnostic coverage for `lastprivate` parsing and legality on `master taskloop simd` for OpenMP 4.5 and 5.0, in both full and simd-only modes.
- Important symbols: `foomain<I,C>` and `main` cover malformed clauses, invalid expressions, incomplete/const/threadprivate/shared variables, constructor and assignment accessibility, loop-var conflicts, and allocator warnings; `bar` adds array-parameter coverage.
- Dependencies/configuration: version split matters mainly for the loop iteration variable rule, where the same clause is “predetermined as linear” with distinct 4.5/5.0 notes.
- Integration role: ensures Sema rejects non-assignable or non-copyable lastprivate objects and enforces OpenMP data-sharing restrictions specific to taskloop+simd.
- Risks/study notes: many cases hinge on subtle C++ properties like private copy constructors and mutable fields; the file doubles as a catalog of what object traits lastprivate requires beyond plain type completeness.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_linear_messages.cpp`
- Purpose: parser and Sema coverage for `linear(...)` on `master taskloop simd`, including old modifier syntax, OpenMP 5.2 syntax updates, step expressions, and type rules.
- Important symbols: `xxx` checks uninitialized step use; `test_linear_colons()` stresses colon parsing vs `::`; templates `test_template`, `test_warn`, and `foomain` exercise integral/pointer requirements, zero-step warnings, and versioned modifier syntax; `linear_modifiers` isolates `val/uval/ref`.
- Dependencies/configuration: `OMP52` toggles newer `linear(list: [modifier,] step(...))` syntax and associated exclusivity/duplication errors; allocator warnings are also covered.
- Integration role: validates the clause parser, modifier normalization, object-type checks, and the connection between loop semantics and per-iteration linear stepping.
- Risks/study notes: colon-heavy tests are intentionally parser-fragile; this file is the clearest place here to see how Clang handled the 5.2 syntax migration while preserving older diagnostic behavior.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_loop_messages.cpp`
- Purpose: canonical-loop semantic coverage for the `master taskloop simd` associated loop nest, including integer loops, iterator loops, step-direction analysis, break/throw restrictions, and collapse interactions.
- Important symbols: `test_iteration_spaces()` covers canonical forms, increment legality, predetermined linear treatment of the iteration variable, threadprivate/register/global variables, and range-for rejection; iterator types `GoodIter`, `Iter0`, `Iter1` plus templates `TC`/`dotest_gt` probe random-access iterator support.
- Dependencies/configuration: versioned checks (`omp4` vs `omp5`) mainly distinguish valid condition operators, especially `!=`; C++ EH is enabled to test simd-region bans on `try`/`throw`/`return`.
- Integration role: this is the core Sema loop-form test for the directive, ensuring taskloop+simd inherits both taskloop canonical-loop rules and simd region control-flow restrictions.
- Risks/study notes: diagnostics depend on overload resolution details for iterator arithmetic, so small library/operator changes can shift failures; useful for studying how Clang computes trip counts and enforces monotonic step direction.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_misc_messages.c`
- Purpose: C-side miscellaneous diagnostics for the directive, covering top-level misuse, missing loop statements, invalid clauses, clause parsing basics, collapse semantics, and OpenMP 4.5 vs 5.0 `nontemporal` support.
- Important symbols: `test_branch_protected_scope`, `test_invalid_clause`, `test_non_identifiers`, `test_collapse`, `test_private/lastprivate/firstprivate`, `test_loop_messages`, and `test_nontemporal` isolate individual directive and clause families.
- Dependencies/configuration: versioned prefixes (`omp45`, `omp50`) are mainly for `nontemporal`; plain C also exercises `__int128` narrowing warnings in loop variables.
- Integration role: complements the C++ files by checking parser/Sema behavior without class semantics and by validating directive-level rules such as “statement must be a for loop” and branch protection.
- Risks/study notes: many failures are intentionally parser-adjacent and sensitive to exact token recovery; the file is a compact map of directive-level acceptance rules before C++ object semantics get involved.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_num_tasks_messages.cpp`
- Purpose: focused diagnostics for the `num_tasks(...)` clause on `master taskloop simd`.
- Important symbols: template `tmain` and `main` cover missing parentheses, malformed expressions, extra trailing tokens, non-value names, duplicate `num_tasks`, zero/negative constants, and conflict with `grainsize`.
- Dependencies/configuration: uses only `-verify` under both `-fopenmp` and `-fopenmp-simd`; no version split here.
- Integration role: ensures taskloop-specific partitioning clauses are parsed and semantically constrained correctly on the combined `master taskloop simd` form.
- Risks/study notes: narrow in scope but important because `num_tasks` and `grainsize` exclusivity is a taskloop rule, not a generic clause rule.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_priority_messages.cpp`
- Purpose: focused diagnostics for the `priority(...)` clause on `master taskloop simd`.
- Important symbols: same structure as the `num_tasks` test, but for `priority`: malformed forms, duplicates, non-value identifiers, extra tokens, and negative-value rejection; `priority(0)` is accepted.
- Dependencies/configuration: `-verify` under both OpenMP modes; no version-specific branches in this file.
- Integration role: checks that task-priority expressions are accepted as integer expressions and that only non-negative constants are rejected at compile time.
- Risks/study notes: intentionally minimal; best read alongside `num_tasks` to distinguish generic clause-expression parsing from clause-specific value-range constraints.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_private_codegen.cpp`
- Purpose: IR regression for `private(...)` lowering on `master taskloop simd`, with class/object, array, lambda, block, template, and simd-only variants.
- Important symbols: `S<T>` supplies non-trivial construction/destruction; `tmain<T>` and `main` allocate private task storage for scalars, arrays, and class objects; `MAIN_DUP`/`TMAIN_DUP` reconstruct duplicate task privates; destructor helpers tear down non-trivial copies.
- Dependencies/configuration: full mode checks `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, and a trailing `#pragma omp task`; `SIMD-ONLY0` ensures those runtime calls vanish with `-fopenmp-simd`.
- Integration role: validates that private variables are not captured from original storage, but are instead default-initialized inside the task object and remapped into the outlined task body.
- Risks/study notes: layout/constructor expectations are brittle; this file is useful for contrasting `private` with `lastprivate`, since here there is no copy-back path and capture structs are intentionally empty.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_private_messages.cpp`
- Purpose: semantic coverage for `private(...)` on `master taskloop simd`, including member expressions inside class methods and templates.
- Important symbols: `S4`, `S5`, `S6<T>`, and `S7<T>` test `private(a)`, `private(this->a)`, base/member qualification, and rejection of data members accessed through another object (`s.a`, `s.T::a`); `foomain` and `main` cover generic parser/type/threadprivate/shared cases.
- Dependencies/configuration: allocator warnings on `omp_thread_mem_alloc` are checked in constructors; instantiation notes confirm template-path diagnostics.
- Integration role: ensures Sema treats current-object members specially, allows valid member privatization, and rejects non-current-object/member expressions even when syntactically similar.
- Risks/study notes: this file is rich in C++ member-access edge cases; useful for studying how OpenMP clause parsing interacts with `this`, dependent bases, and current class context.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_reduction_codegen.cpp`
- Purpose: LLVM IR regression for ordinary `reduction(...)` on `master taskloop simd`, including scalar, threadprivate reference, class-array section, and VLA reductions.
- Important symbols: `S` plus `declare reduction(+:S:...)` exercise user-defined reduction lowering; `main` reduces `sum`, `c[:n]`, `d`, and `e`; FileCheck targets generated reduction init/combine/fini helpers and task reduction descriptor setup.
- Dependencies/configuration: compiled for `powerpc64le-unknown-linux-gnu` with debug info and `-fnoopenmp-use-tls`; simd-only mode must emit no `__kmpc` runtime calls.
- Integration role: validates how Clang lowers taskloop-simd reductions into taskgroup/task reduction runtime descriptors, especially for array sections and threadprivate-backed storage.
- Risks/study notes: heavily ABI- and target-sensitive because it checks descriptor sizes, pointer arithmetic, and debug-info presence; good reference for how reduction array sections are converted into byte-size spans and helper callbacks.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_reduction_messages.cpp`
- Purpose: broad parser/Sema coverage for `reduction(...)` on `master taskloop simd` across OpenMP 4.5/5.0/5.2/6.0 and both OpenMP modes.
- Important symbols: `xxx` checks uninitialized reduction variables; `foobar` shows a valid reference reduction; `S7` covers the task-based requirement for addressable reduction items on bit-fields; `tmain<T>` and `main` span malformed syntax, versioned operator support, type legality, data-sharing constraints, duplicate appearances, allocator warnings, `nogroup` incompatibility, and forbidden `task` modifier.
- Dependencies/configuration: versioned prefixes mainly track reduction-operator set changes and `-` deprecation/removal; extensive `expected-note` annotations tie errors back to declarations and template instantiations.
- Integration role: this is the primary semantic safety net for reduction handling on the directive, combining ordinary reduction rules with taskloop-specific exclusions.
- Risks/study notes: extremely diagnostic-text sensitive; useful as a checklist of reduction legality rules, especially where `master taskloop simd` differs from plain `parallel for simd` or task-based reductions.
