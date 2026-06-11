## `sources/llvm-project/clang/test/OpenMP/taskgroup_ast_print.cpp`
- Purpose: AST-print regression test for `#pragma omp taskgroup`, especially canonical printing of `task_reduction` clauses across ordinary code, templates, inheritance, array sections, and PCH reuse.
- Important symbols/configuration: `S1` defines overloaded reduction operators; `S7<T>` and `S8` exercise dependent/member-qualified reduction operands like `this->a`, `this->b[:]`, `S7<S1>::a`; `CHECK` lines lock in normalized pragma text; dual `-fopenmp` and `-fopenmp-simd` runs plus PCH round-trip.
- Dependencies: Clang test harness (`%clang_cc1`, `FileCheck`); OpenMP parser/AST printer; C++11 template and inheritance semantics.
- Integration role: Guards the printer’s lowering/canonicalization path so parsed OpenMP clauses survive template instantiation and PCH serialization with stable emitted syntax.
- Risks: Sensitive to benign formatting/canonicalization changes in AST printing; mixes dependent names and array sections, so parser/printer bugs can surface as brittle check churn.
- Study notes: Compare how source forms like `S7 < S1 > ::a` are expected to print as `this->S7<S1>::a`; taskgroup without clauses is also checked for exact empty pragma reproduction.

## `sources/llvm-project/clang/test/OpenMP/taskgroup_codegen.cpp`
- Purpose: LLVM IR codegen test for plain `taskgroup` regions, exception behavior, debug info, PCH reuse, and the IRBuilder path.
- Important symbols/configuration: `foo()` calls external `mayThrow()` to force EH paths; `main()` has one trivial taskgroup and one throwing call inside taskgroup; `parallel_taskgroup()` verifies outlined parallel region codegen; `CHECK1`, `DEBUG1`, and `CHECK2` distinguish normal, debug, and `-fopenmp-enable-irbuilder` output.
- Dependencies: OpenMP runtime entry points `__kmpc_taskgroup`, `__kmpc_end_taskgroup`, `__kmpc_fork_call`; C++ EH personality `__gxx_personality_v0`; debug metadata generation.
- Integration role: Confirms that taskgroup scopes bracket user code correctly in IR, including inside outlined parallel regions and across two codegen pipelines.
- Risks: IR checks are tightly coupled to runtime call ordering, block naming, and EH structure; refactors in CodeGen or IRBuilder can require synchronized updates.
- Study notes: The `-fopenmp-simd` runs assert absence of OpenMP runtime calls, making this file a useful discriminator between full OpenMP and SIMD-only parsing.

## `sources/llvm-project/clang/test/OpenMP/taskgroup_messages.cpp`
- Purpose: Frontend diagnostics test for basic `taskgroup` syntax/semantics, including parser recovery, statement expectations, label scope, and ordinary warnings flowing through taskgroup bodies.
- Important symbols/configuration: `xxx()` checks uninitialized-use diagnostics inside a taskgroup body; `main()` covers extra tokens, missing statements, nested taskgroups, and placement in loop nests; `foo()` tests illegal jumps into/out of taskgroup blocks via labels `L1`/`L2`.
- Dependencies: `-verify` expected diagnostics, OpenMP parser, standard C/C++ label scope rules, uninitialized-variable analysis.
- Integration role: Ensures `taskgroup` behaves like a structured block in Sema and that OpenMP parsing does not suppress ordinary control-flow diagnostics.
- Risks: Diagnostic wording/location is intentionally pinned; parser recovery changes can cascade into many expected line-specific failures.
- Study notes: This file is mostly about structured-block legality rather than runtime behavior; the nested loop examples verify parser acceptance of repeated taskgroups in compound constructs.

## `sources/llvm-project/clang/test/OpenMP/taskgroup_task_reduction_codegen.cpp`
- Purpose: IR codegen regression test for `taskgroup task_reduction(...)` and `allocate(...)`, including scalars, arrays, VLAs, class types, nested taskgroups, and debug info for generated reduction helpers.
- Important symbols/configuration: allocator handles (`omp_pteam_mem_alloc`, etc.) are declared to drive clause parsing; `S` has ctor/dtor/copy/`operator+` so class reductions require init/fini/combiner thunks; checks cover `__kmpc_taskred_init`, reduction descriptor arrays, helper functions like `[[AINIT]]`, `[[CCOMB]]`, `[[VLAINIT]]`, and emitted debug subprograms.
- Dependencies: OpenMP runtime task reduction ABI, LLVM IR for VLAs and helper thunks, destructor/copy-constructor emission for aggregate reduction items.
- Integration role: Validates Clang’s ABI contract for task reductions: descriptor layout, init/fini/combiner callbacks, VLA sizing, and nested taskgroup reduction initialization.
- Risks: Extremely ABI-sensitive; any change in runtime descriptor fields, helper emission order, or VLA handling will break many checks. VLA/threadprivate-cached logic is especially brittle.
- Study notes: Useful as a map of the task reduction ABI surface: scalar reductions use null fini hooks, class arrays get full init/fini/combiner hooks, and VLAs route through cached per-thread size storage.

## `sources/llvm-project/clang/test/OpenMP/taskgroup_task_reduction_messages.cpp`
- Purpose: Exhaustive diagnostics coverage for `taskgroup task_reduction`, including syntax errors, operator legality, object-type restrictions, versioned deprecation of `-`, array-section rules, sharing semantics, and template instantiation cases.
- Important symbols/configuration: many crafted types (`S1`..`S6`) encode incomplete types, private operators/ctors, non-assignable objects, threadprivate vars, const objects, and references; run matrix spans OpenMP 5.1, 5.2, and 6.0 to pin version-specific errors/warnings.
- Dependencies: OpenMP clause parsing/Sema, version gating, C++ overload/access rules, threadprivate semantics, reduction operator validation.
- Integration role: Acts as a semantic conformance suite for task reductions, especially where OpenMP rules intersect with C++ type system constraints.
- Risks: Very dense and diagnostic-fragile; a single parser recovery or wording adjustment can shift many expected diagnostics. Template instantiation paths add secondary failure modes.
- Study notes: Watch the explicit OpenMP 6.0 change where `-` ceases to be an accepted builtin reduction identifier; this file documents that transition clearly.

## `sources/llvm-project/clang/test/OpenMP/taskloop_ast_print.cpp`
- Purpose: AST-print regression test for `taskloop`, covering standard clauses, `taskgroup`/`task_reduction` interaction, nested cancel/cancellation point printing, templates, and OpenMP 6.0 `threadset`/`transparent`.
- Important symbols/configuration: `tmain<T,N>` and `main()` build representative taskloop forms with `if(taskloop: ...)`, `priority`, `grainsize`, `num_tasks`, `reduction`, `in_reduction`, `allocate`, `nogroup`, `collapse`; `OMP60` block adds `threadset(omp_team|omp_pool)` and `transparent(...)` with `omp_import/export/impex`.
- Dependencies: AST printer normalization, OpenMP 6.0 syntax support, PCH serialization, FileCheck text expectations.
- Integration role: Ensures new and existing taskloop clauses reprint in canonical form and remain stable through template instantiation and PCH include flows.
- Risks: Printer formatting changes, especially around clause spacing and default arguments like `transparent`, can invalidate checks. OpenMP 6.0 additions broaden brittleness.
- Study notes: This file is a good quick index of supported taskloop syntax, including rare clauses like `transparent` and `threadset`.

## `sources/llvm-project/clang/test/OpenMP/taskloop_codegen.cpp`
- Purpose: IR codegen test for `taskloop`, including implicit/explicit taskgrouping, `priority`, `nogroup`, `grainsize`, `num_tasks`, collapsed loops, cancellation, class-based loop vars, and OpenMP 6.0 `threadset`/`transparent`.
- Important symbols/configuration: `main()` contains multiple taskloop forms; `S` constructor tests taskloop inside a constructor; `St` exercises class induction variables; `CHECK6` verifies OpenMP 6.0 clause bits reflected in task flags/privates for `threadset` and `transparent`.
- Dependencies: OpenMP runtime `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, `__kmpc_taskgroup`, cancellation runtime calls; Clang outlined task entry generation.
- Integration role: Verifies end-to-end lowering from pragma clauses to runtime task descriptors and task entry functions, including clause-dependent flags and captured state.
- Risks: IR checks depend on exact task struct layout, flag encodings, and helper naming. The OpenMP 6.0 flag values (`i32 129`, `257`, `289`) are especially ABI-coupled.
- Study notes: Compare grouped vs `nogroup` cases to see when `__kmpc_taskgroup`/`__kmpc_end_taskgroup` are emitted; the file also shows how cancellation is represented inside task entry code.

## `sources/llvm-project/clang/test/OpenMP/taskloop_collapse_messages.cpp`
- Purpose: Diagnostics test for the `collapse` clause on `taskloop`.
- Important symbols/configuration: template `tmain<T,S,N,ST>` and `main()` feed non-constant expressions, non-positive integers, duplicate `collapse` clauses, invalid identifiers/types, malformed parentheses, and mismatched loop nest depth; notes on “as specified in 'collapse' clause” pin error attribution.
- Dependencies: OpenMP clause parser, constant-expression evaluation, loop-associated-statement analysis, template instantiation diagnostics.
- Integration role: Ensures `taskloop collapse` obeys both syntax rules and loop-structure requirements, including exact loop-count enforcement.
- Risks: Recovery after malformed clauses can shift subsequent loop-count diagnostics; constant-expression rules differ slightly between pre-C++11 and later modes, which this file intentionally exercises.
- Study notes: The strongest semantic checks here are not parser-only: they verify that the claimed collapse depth matches the number of immediately associated `for` loops.

## `sources/llvm-project/clang/test/OpenMP/taskloop_final_messages.cpp`
- Purpose: Diagnostics coverage for the `final` clause on `taskloop`.
- Important symbols/configuration: template and non-template variants test missing parentheses, empty expressions, malformed expressions, duplicate `final` clauses, identifier/type misuse, and parser recovery on junk tokens like `argc argc` or `1 0`.
- Dependencies: OpenMP clause parser, expression parsing/type lookup, `-verify` diagnostics.
- Integration role: Confirms `final` accepts only a single valid scalar expression and rejects malformed constructs consistently on taskloop directives.
- Risks: Mostly parser-diagnostic brittle; because the semantics are simple, small wording or recovery changes can force updates across many lines.
- Study notes: Unlike some clause tests, this file is narrowly scoped to syntax/duplication and does not probe deeper lowering behavior.

## `sources/llvm-project/clang/test/OpenMP/taskloop_firstprivate_codegen.cpp`
- Purpose: IR codegen test for `taskloop firstprivate`, with scalar, array, class, aligned variable, lambda/block captures, static globals, and VLA/array parameters under alternate compile modes.
- Important symbols/configuration: template `S<T>` provides copy ctor/dtor behavior; `tmain<T>()` and `main()` exercise duplicated class/array entries in `firstprivate`; `LAMBDA`, `BLOCKS`, and `ARRAY` modes validate capture rewriting in lambdas/blocks and array parameter handling; checks inspect private-storage layout, copy construction, memcpy of arrays, mapping helpers, duplicator function, and destructor hook emission.
- Dependencies: OpenMP taskloop lowering, C++ copy construction/destruction semantics, lambda/block capture codegen, runtime task descriptor ABI.
- Integration role: Verifies that firstprivate values are materialized in task-private storage correctly and remapped into the outlined task entry, including complex class-array cases.
- Risks: Highly coupled to task-private layout and helper function generation. Duplicate firstprivate entries and aligned storage make this especially sensitive to codegen refactors.
- Study notes: Compare with the lastprivate codegen file: firstprivate emphasizes initial copy-in plus destructor cleanup, but not write-back to original variables.

## `sources/llvm-project/clang/test/OpenMP/taskloop_firstprivate_messages.cpp`
- Purpose: Diagnostics suite for `taskloop firstprivate`.
- Important symbols/configuration: tests malformed clause syntax, invalid expressions, incomplete types, inaccessible constructors, array/object copying constraints, threadprivate rejection, interaction with `allocate`, loop-variable restrictions, conflicts with `private`/`reduction`, and uninitialized warnings on captured vars.
- Dependencies: OpenMP Sema for data-sharing clauses, C++ constructor/access control, threadprivate rules, clause interaction checks, uninitialized analysis.
- Integration role: Pins the legality rules for which entities may appear in `firstprivate` on taskloops, including how surrounding parallel-region sharing attributes affect acceptability.
- Risks: Many diagnostics are path-dependent and context-sensitive; changes in constructor selection notes or clause-conflict ordering can cause churn.
- Study notes: Good reference for predetermined data-sharing rules: taskloop induction variables cannot be `firstprivate`, and reduction vars from enclosing parallel constructs cannot reappear as task `firstprivate`.

## `sources/llvm-project/clang/test/OpenMP/taskloop_grainsize_messages.cpp`
- Purpose: Diagnostics test for `grainsize` on `taskloop`.
- Important symbols/configuration: template and non-template cases cover missing/empty expressions, malformed syntax, duplicate `grainsize`, invalid identifiers/types, non-positive values, and mutual exclusivity with `num_tasks`.
- Dependencies: OpenMP clause parsing, integer constant/value validation, clause compatibility checking.
- Integration role: Ensures `grainsize` is parsed as a single strictly positive integer expression and that semantic exclusivity with `num_tasks` is enforced.
- Risks: Parser recovery changes can alter where the mutual-exclusion or positivity diagnostics land; otherwise this file is relatively straightforward.
- Study notes: This file shows that `grainsize` need not be constant, only positive; constant-expression enforcement is not the core requirement here.

## `sources/llvm-project/clang/test/OpenMP/taskloop_in_reduction_codegen.cpp`
- Purpose: IR codegen regression for `taskloop in_reduction` nested under `taskgroup task_reduction`, including scalar, float, class-array, and VLA reduction items.
- Important symbols/configuration: outer taskgroups establish reduction descriptors via `__kmpc_taskred_init`; inner `parallel` + `taskloop in_reduction` captures reduction descriptor pointers into outlined tasks; helper functions `.red_init*`, `.red_comb*`, `.red_fini.` encode reduction ABI for each type/category.
- Dependencies: OpenMP task-reduction runtime ABI, taskloop lowering, parallel outlining, threadprivate caching for VLA lengths, C++ ctor/dtor/copy support for `S`.
- Integration role: Confirms that `in_reduction` taskloops connect to the preexisting taskgroup reductions by passing descriptor pointers through outlined regions and task-private maps, then fetching per-thread reduction storage with `__kmpc_task_reduction_get_th_data`.
- Risks: Very sensitive to runtime ABI and helper function generation details. The nested parallel + taskloop structure makes capture layout and pointer plumbing easy to break.
- Study notes: This file is especially useful for understanding the bridge between `task_reduction` declaration time and `in_reduction` consumption time in generated IR.

## `sources/llvm-project/clang/test/OpenMP/taskloop_in_reduction_messages.cpp`
- Purpose: Exhaustive diagnostics suite for `taskloop in_reduction`, including syntax, operator/version legality, matching with enclosing `task_reduction`, object/type restrictions, duplicate entries, array-section rules, and allocator warnings.
- Important symbols/configuration: small `foobar*` helpers test operation matching between `task_reduction` and `in_reduction`; template `tmain<T>` and `main()` mirror the rich type matrix used in task_reduction tests; OpenMP 5.1/5.2/6.0 runs pin version-specific acceptance of `-`.
- Dependencies: OpenMP clause parsing/Sema, version gating, reduction-operation compatibility checks, C++ access/type rules, threadprivate and sharing analysis.
- Integration role: Enforces the key semantic contract that `in_reduction` must correspond to an existing compatible reduction context and reduction identifier.
- Risks: Dense and brittle like the task_reduction messages test; mismatched-operation diagnostics depend on prior successful establishment of an enclosing reduction context.
- Study notes: The early `foobar4` case is important: `in_reduction` without a surrounding matching task reduction is intentionally rejected semantically, not just syntactically.

## `sources/llvm-project/clang/test/OpenMP/taskloop_lastprivate_codegen.cpp`
- Purpose: IR codegen test for `taskloop lastprivate`, covering scalar/class/array write-back, lambda/block captures, static globals, VLA/array parameters, and loop-variable write-back mode.
- Important symbols/configuration: template `S<T>` and alternate compile modes (`LAMBDA`, `BLOCKS`, `ARRAY`, `LOOP`) drive different lastprivate scenarios; checks focus on task-private storage plus conditional copy-out from private values to original captured storage at task completion, duplicator helpers, and destructor cleanup.
- Dependencies: OpenMP taskloop lowering, C++ construction/destruction/assignment semantics, lambda/block capture lowering, runtime taskloop ABI.
- Integration role: Verifies the two-phase lastprivate model: create private copies for task execution, then selectively write final iteration values back to shared/original storage.
- Risks: More subtle than firstprivate because correctness depends on final-iteration detection and copy-out ordering. ABI/layout refactors or loop-final-value logic changes will break many checks.
- Study notes: Compare with firstprivate codegen: the distinguishing feature is the presence of conditional write-back paths in task entry and duplication helpers, plus support for loop induction variable lastprivate in `LOOP` mode.

## `sources/llvm-project/clang/test/OpenMP/taskloop_lastprivate_messages.cpp`
- Purpose: Diagnostics suite for `taskloop lastprivate`.
- Important symbols/configuration: tests malformed syntax, invalid expressions, incomplete and const-qualified types, inaccessible ctors/assignment operators, mutable-field edge cases, threadprivate rejection, `allocate` interaction, conflicts with `private`, and legal/illegal combinations with `firstprivate`.
- Dependencies: OpenMP Sema for lastprivate, C++ copy/assignment accessibility and constness, threadprivate and data-sharing analysis.
- Integration role: Pins which entities may legally participate in lastprivate and which operations are required for copy-out into the original object after task completion.
- Risks: Sensitive to constructor/assignment note wording and to exact interpretation of const-qualified objects with mutable fields. Different OpenMP version runs may also alter acceptance of newer modifiers.
- Study notes: The semantic distinction from firstprivate is clear here: lastprivate needs assignability/copy-back, so objects like `S3` fail on private `operator=`, while some const objects fail even if they were copy-constructible.
