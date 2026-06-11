## `sources/llvm-project/clang/test/OpenMP/master_taskloop_lastprivate_messages.cpp`
- Purpose: negative/positive semantic test for `#pragma omp master taskloop lastprivate` in C++, run under OpenMP 4.5 and 5.0 plus `-fopenmp-simd`, with `-verify` expected diagnostics.
- Important symbols/configuration: helper classes `S1`-`S6` encode incomplete types, const objects, private constructors, private assignment, static members, arrays, references, and `threadprivate` globals (`h`, `A::x`). `foomain` and `main` exercise parse errors, non-variable expressions, incompatible storage (`threadprivate`, `shared`, `private`), const/incomplete/class-copy constraints, and the `allocate(omp_thread_mem_alloc: ...)` warning path.
- Dependencies/integration role: tied to Clang OpenMP semantic analysis for `lastprivate` on `master taskloop`; version split is visible in `conditional:` handling and general clause acceptance. Study notes/risk: this file is dense with overlapping failure modes, so changes in diagnostic precedence or data-sharing rules can break many expectations at once.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_loop_messages.cpp`
- Purpose: canonical-loop validator for `master taskloop`, covering integer loops, pointer/random-access iterator loops, template-instantiated loop steps, and prohibited control flow.
- Important symbols/configuration: `test_iteration_spaces`, `test_with_random_access_iterator`, `TC`, `dotest_gt`, `test_loop_break`, and `test_loop_eh` drive diagnostics for initializer/condition/increment canonical form, loop-step sign consistency, `collapse`, iterator arithmetic requirements, `threadprivate` loop vars, and `break`/`return`/exception behavior inside taskloop regions.
- Dependencies/integration role: exercises Sema checks shared with OpenMP `for`-like constructs but specialized to `master taskloop`; version labels `omp4` vs `omp5` show changed acceptance of `!=`. Study notes/risk: iterator cases are especially ABI-adjacent because they depend on overload resolution for `operator-`, `operator+`, `+=`, and category traits.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_misc_messages.c`
- Purpose: C-language smoke test for directive placement, trailing-token handling, protected-scope branching, and basic clause parsing on `master taskloop`.
- Important symbols/configuration: `test_no_clause`, `test_branch_protected_scope`, `test_invalid_clause`, `test_non_identifiers`, `test_collapse`, `test_private`, `test_lastprivate`, `test_firstprivate`, and `test_loop_messages` cover bare directives, `goto`/`return` out of regions, duplicate `nogroup`, malformed clauses, `collapse` arity/value checking, and 128-bit loop variable narrowing.
- Dependencies/integration role: validates frontend diagnostics in plain C, complementing the C++-heavy files. Study notes/risk: many cases intentionally rely on “extra tokens ignored” recovery, so parser recovery changes will affect expected wording and line targeting.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_num_tasks_messages.cpp`
- Purpose: dedicated parser/semantic test for the `num_tasks(...)` clause on `master taskloop`.
- Important symbols/configuration: template `tmain` and `main` cover missing parentheses, empty expressions, extra tokens, ternary expressions, duplicate `num_tasks`, non-value identifiers (`S`, `S1`), non-positive integer arguments, and mutual exclusion with `grainsize`.
- Dependencies/integration role: isolates one clause so regressions in clause parsing or semantic validation are easy to localize. Study notes/risk: duplicated template and non-template coverage ensures both dependent and non-dependent expression paths stay aligned.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_priority_messages.cpp`
- Purpose: dedicated semantic/parsing test for `priority(...)` on `master taskloop`.
- Important symbols/configuration: mirrors the `num_tasks` structure but with `priority`, including malformed syntax, dependent expressions, duplicate clause rejection, bad identifiers, and the non-negative integer rule (`0` accepted, `-1` rejected).
- Dependencies/integration role: targets Clang’s task-priority clause checking specifically for `master taskloop`. Study notes/risk: because `priority` accepts zero while `num_tasks`/`grainsize` do not, this file guards an easy class of copy-paste validation bugs.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_private_codegen.cpp`
- Purpose: LLVM IR codegen test for `master taskloop private(...)`, including ordinary C++, lambda, blocks, templates, PCH reuse, and VLA/array cases.
- Important symbols/configuration: FileCheck asserts task allocation via `__kmpc_omp_task_alloc`, launch via `__kmpc_taskloop`, synthesized private storage layouts, mapping helpers, duplication callbacks, and destructor callbacks; `SIMD-ONLY0-NOT` ensures `-fopenmp-simd` emits no runtime tasking calls.
- Dependencies/integration role: verifies Clang OpenMP lowering into libomp taskloop ABI structures, especially private object construction/destruction and task duplication. Study notes/risk: the checked struct layouts, callback signatures, and task flags are brittle but high-value because they protect ABI-sensitive lowering details.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_private_messages.cpp`
- Purpose: semantic test for `private(...)` on `master taskloop`, including member expressions inside classes/templates and interaction with `allocate`.
- Important symbols/configuration: classes `S4`-`S7` embed directives in constructors/operators to test `this->a`, base-member qualification, and rejection of `s.a` from other objects; `foomain`/`main` cover malformed syntax, incomplete/threadprivate variables, copy-constructibility, reference aliases, and static locals.
- Dependencies/integration role: exercises data-sharing analysis for private copies on a task-generating directive. Study notes/risk: member-expression acceptance rules are subtle here; these tests pin down what counts as “data member of current class” versus an invalid arbitrary member access.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_reduction_codegen.cpp`
- Purpose: codegen test for task reductions on `master taskloop`, including scalar, array section, reference, VLA, user-declared reduction type, and `threadprivate` interaction.
- Important symbols/configuration: `#pragma omp declare reduction(+:S:...)` plus `main` trigger generation of `kmp_taskred_input_t` descriptors, reduction init/combine/fini helpers, `__kmpc_taskgroup`, `__kmpc_taskred_init`, `__kmpc_task_reduction_get_th_data`, and `__kmpc_threadprivate_cached`.
- Dependencies/integration role: covers lowering from OpenMP reduction clauses to libomp task-reduction runtime calls and helper functions, with debug-info checks included. Study notes/risk: this file is the strongest guard for reduction descriptor sizing and helper emission order, so runtime ABI or lowering refactors will surface here first.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_reduction_messages.cpp`
- Purpose: exhaustive semantic diagnostic suite for `reduction(...)` on `master taskloop`, across OpenMP 4.5, 5.0, 5.2, and 6.0.
- Important symbols/configuration: numerous classes model incomplete types, constness, overloaded operators, addressability, references/aliases, `threadprivate`, and array elements; tests cover parser recovery, allowed reduction identifiers, versioned deprecation of `-`, `min/max` type restrictions, `nogroup` incompatibility, `task` modifier rejection, duplicate reductions, and “same object in all threads” checks.
- Dependencies/integration role: central Sema regression suite for taskloop reductions, with explicit version labels (`omp45`, `omp50`, `omp52`, `omp60`). Study notes/risk: because this file mixes parser, overload resolution, OpenMP version gating, and data-sharing rules, small implementation changes can cascade into many expected-diagnostic shifts.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_aligned_messages.cpp`
- Purpose: semantic test for `aligned(...)` on `master taskloop simd`, including namespace qualification, alignment expressions, template constant arguments, and accepted operand categories.
- Important symbols/configuration: `B`, `X::x`, global pointer `z`, `test_template`, `test_warn`, and `foomain`/`main` cover colon parsing, nested-name-specifier mistakes, non-power-of-two warnings, strictly positive alignment checks, pointer/array/reference-to-pointer requirements, and constant-expression failures.
- Dependencies/integration role: validates SIMD-specific clause semantics layered on top of taskloop parsing. Study notes/risk: this file protects a parser corner where `:` can mean either clause separator or C++ scope syntax, so tokenization/recovery changes are risky.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_ast_print.cpp`
- Purpose: AST-print fidelity test for `master taskloop simd` pragmas, including OpenMP 5.0 vs 5.1 spelling differences.
- Important symbols/configuration: template `tmain` and `main` combine many clauses (`allocate`, `if(taskloop:...)`, `default`, `untied`, `priority`, `safelen`, `linear`, `aligned`, `grainsize`, `reduction`, `in_reduction`, `collapse`, `num_tasks`, `nontemporal`, `order`). `FileCheck` asserts exact reprinted pragma text, with `OMP50` using `order(concurrent)` and `OMP51` using `order(unconstrained:concurrent)`.
- Dependencies/integration role: guards AST pretty-printing rather than Sema/codegen, useful for tooling and serialization stability. Study notes/risk: printer formatting and clause-order normalization are intentionally locked down here.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_codegen.cpp`
- Purpose: LLVM IR lowering test for `master taskloop simd`, verifying runtime calls, task flags, taskgroup behavior, collapsed-loop bounds, and SIMD metadata differences between OpenMP 4.5 and 5.0.
- Important symbols/configuration: `main` and `S::S(int)` generate taskloop runtime calls with `priority`, `nogroup`, `grainsize`, `num_tasks`, `if`, `collapse`, `simdlen`, and `safelen`; FileCheck inspects `__kmpc_master`, `__kmpc_taskgroup`, `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, task descriptor fields, and loop metadata like `llvm.loop.vectorize.width/enable`.
- Dependencies/integration role: validates combined taskloop+SIMD lowering and version-specific payload sizing/if-clause representation. Study notes/risk: this is ABI-sensitive and metadata-sensitive; changes in task flags, helper signatures, or vectorization metadata ordering will break it.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_collapse_messages.cpp`
- Purpose: parser/semantic test for `collapse(...)` on `master taskloop simd`, including template-dependent constant expressions.
- Important symbols/configuration: template `tmain` and `main` cover missing parens, non-constant or non-positive arguments, duplicate `collapse`, extra tokens, invalid identifiers, and the requirement that the following statement provide exactly the declared number of nested `for` loops.
- Dependencies/integration role: specializes collapse checking for the combined taskloop+SIMD directive. Study notes/risk: dependent constant-expression cases and “expected N loops” diagnostics are good indicators of whether semantic analysis still delays evaluation correctly.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_final_messages.cpp`
- Purpose: focused syntax/semantic test for `final(...)` on `master taskloop simd`.
- Important symbols/configuration: template `tmain` and `main` exercise malformed syntax, duplicate `final`, dependent/non-dependent expressions, non-value identifiers, assignment expressions inside the clause, and accepted ordinary expressions like ternaries or `argc`.
- Dependencies/integration role: isolates one clause’s validation on the combined directive. Study notes/risk: mostly parser recovery coverage, so wording/order of diagnostics is the primary brittle surface.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_firstprivate_codegen.cpp`
- Purpose: LLVM IR lowering test for `master taskloop simd firstprivate(...)`, with ordinary C++, lambdas, blocks, templates, PCH, and array/VLA operands.
- Important symbols/configuration: FileCheck asserts capture structs for originals, private storage initialization by copy construction or memcpy, private mapping callbacks, task duplication callbacks, destructor emission, and lambda/block handling for `g` and `sivar`; `SIMD-ONLY0-NOT` again ensures no task runtime under `-fopenmp-simd`.
- Dependencies/integration role: validates firstprivate lowering for taskloop-simd, especially copy semantics for class arrays and aligned scalars. Study notes/risk: this file is a strong regression net for constructor selection, captured-shared layout, and per-task private initialization ordering.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_firstprivate_messages.cpp`
- Purpose: semantic diagnostic suite for `firstprivate(...)` on `master taskloop simd`.
- Important symbols/configuration: `S1`-`S6`, `threadprivate` globals, and template `foomain` cover malformed clause syntax, incomplete types, forbidden expressions, copy-constructor accessibility, const-array copying, `threadprivate` rejection, `allocate(omp_thread_mem_alloc: ...)` warnings, interaction with `lastprivate`, loop-index “predetermined as linear” restrictions, and conflict with outer `reduction`.
- Dependencies/integration role: tests combined taskloop+SIMD data-sharing semantics, which differ from plain taskloop because the loop variable becomes linear. Study notes/risk: the linear-vs-firstprivate diagnostic paths are a key distinction from non-SIMD files.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_grainsize_messages.cpp`
- Purpose: focused parser/semantic test for `grainsize(...)` on `master taskloop simd`.
- Important symbols/configuration: template `tmain` and `main` validate missing parens, empty/malformed expressions, duplicate clauses, non-value identifiers, non-positive arguments, and mutual exclusion with `num_tasks`.
- Dependencies/integration role: clause-specific regression coverage for the combined directive, run under normal OpenMP and explicit 5.1. Study notes/risk: like the `num_tasks` tests, this file is useful for catching accidental sharing of the wrong numeric validator or incompatibility rule.
