## `sources/llvm-project/clang/test/OpenMP/parallel_generic_loop_codegen.cpp`
Purpose: IR/codegen regression for `#pragma omp parallel loop`, including OpenMP 6.0-only `num_threads(strict: ...)`, `severity(fatal)`, `message("msg")`, `allocate(x)`, `private(x)`, and `collapse(2)`. Important symbols are `foo`, the outlined worker `_Z3foov.omp_outlined`, and runtime calls like `__kmpc_push_num_threads[_strict]`, `__kmpc_fork_call`, `__kmpc_alloc/free`, and `__kmpc_for_static_init_4`; the nested loops are flattened to a 0..4095 iteration space and then reconstructed into `i`/`j`. Integration role: validates Clang front-end lowering plus PCH round-trip stability; main risk is brittleness around exact IR shape, runtime entrypoint choice, and collapsed-loop linearization.

## `sources/llvm-project/clang/test/OpenMP/parallel_generic_loop_messages.cpp`
Purpose: semantic diagnostics for `parallel loop` syntax, nesting, and clause legality. It exercises invalid region nesting (`barrier`, `masked`, `ordered`), duplicate/invalid clauses (`bind`, `collapse`, `num_threads`, `proc_bind`), and data-sharing/reduction/`lastprivate` restrictions, including template-instantiation diagnostics in `templ_test`. Study note: this file is a parser/Sema contract for `parallel loop`; risk is diagnostic churn when clause rules or wording change.

## `sources/llvm-project/clang/test/OpenMP/parallel_if_codegen.cpp`
Purpose: codegen test for `if` on `parallel`, including constant true/false, `if(parallel: ...)`, templates, nested parallel regions, and `-fopenmp-simd` no-runtime behavior. Key lowering pattern is branch-controlled selection between `__kmpc_fork_call` and serialized execution via `__kmpc_serialized_parallel`/`__kmpc_end_serialized_parallel`, with separate outlined helpers for each region. Integration role: checks that Clang preserves OpenMP `if` semantics across normal, templated, and PCH builds; risk is over-specifying helper layout and serialized-path structure.

## `sources/llvm-project/clang/test/OpenMP/parallel_if_codegen_PR51349.cpp`
Purpose: targeted regression for PR51349 around attributes/inlining of outlined functions from `#pragma omp parallel if(0)` versus unconditional parallel. Important symbols are `foo`, `_Z3foov.omp_outlined`, and `_Z3foov.omp_outlined.1`; the test distinguishes serialized lowering for `if(0)` and validates function attrs under default and `-fno-inline`. Integration role: protects optimizer/codegen contracts, especially `alwaysinline` vs `noinline` on generated helpers; risk is sensitivity to attribute policy changes.

## `sources/llvm-project/clang/test/OpenMP/parallel_if_messages.cpp`
Purpose: parser/Sema coverage for `if` clause forms on `parallel`, including malformed syntax, extra tokens, duplicate `if`, invalid directive-name modifiers, and uninitialized condition warnings. It uses templates to ensure the same diagnostics survive dependent contexts and checks that only `parallel:` is permitted as a modifier for this directive. Study note: this is mostly clause grammar validation, so wording and exact recovery behavior are the fragile points.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked.cpp`
Purpose: codegen coverage for `parallel masked`, `parallel masked filter(...)`, and legacy `parallel master`. Important runtime dependencies are `__kmpc_fork_call`, `__kmpc_masked`/`__kmpc_end_masked`, and `__kmpc_master`/`__kmpc_end_master`; each region lowers to an outlined function guarded by a runtime-selected single-thread path. Integration role: verifies the OpenMP 5.1+ `masked` construct and its runtime ABI mapping; risk is drift if `master` compatibility or `masked` lowering changes.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_ast_print.cpp`
Purpose: AST-printer round-trip test for `parallel masked` across templates, inheritance, reductions, array sections, `copyin`, `proc_bind`, `filter`, `if(parallel: ...)`, and `threadprivate`. Important symbols are template classes `S7`, `S8`, `S<T>`, global `thrp`, and `tmain`; the `CHECK` lines assert canonical pretty-printing of qualified members like `this->S7<S1>::a` and reduction syntax. Integration role: protects source-to-AST-to-source fidelity rather than runtime behavior; risk is formatting/canonicalization churn in the printer.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_copyin_messages.cpp`
Purpose: diagnostics for `copyin` on `parallel masked`. It checks clause parsing, requires threadprivate variables, and validates assignability/copy access for classes like `S4`/`S5`, including namespace aliases (`B::x`) and static members (`ST<int>::s`). Study note: this test anchors data environment rules specific to `copyin`; risk is mostly diagnostic wording and access-control edge cases.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_default_messages.cpp`
Purpose: semantic coverage for `default(...)` on `parallel masked`, including OpenMP 5.0/5.1 differences. It validates accepted keywords (`none`, `shared`, and with `OMP51`, also `private`/`firstprivate`), duplicate clause rejection, and enforcement that variables like `argc`, `x`, and `y` be explicitly scoped under restrictive defaults. Integration role: checks directive-specific default-sharing policy; risk is version-gated rule changes.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_firstprivate_messages.cpp`
Purpose: diagnostics for `firstprivate` on `parallel masked`, including parsing, incomplete types, copy-constructor accessibility, threadprivate exclusion, and interactions with enclosing `parallel` clauses. Important cases use classes `S1`-`S6`, references, arrays, static data members, and namespace alias `B::x`; the file also checks uninitialized-value warnings and that loop-local variables may still be firstprivate inside nested constructs. Study note: this is a dense Sema matrix for copy semantics plus data-sharing conflicts, so constructor/access diagnostics are the most fragile areas.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_if_messages.cpp`
Purpose: `if`-clause diagnostics for `parallel masked`, mirroring the plain `parallel` tests but on the combined directive. It validates syntax recovery, duplicate `if`, allowed modifier `parallel:`, rejection of other modifiers like `for:`, and uninitialized-condition warnings. Integration role: ensures `parallel masked` inherits the correct `if` grammar/semantics; risk is mostly diagnostic wording drift.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_message.cpp`
Purpose: general syntax/semantic smoke test for `parallel masked`, including top-level misuse, unexpected clauses like `nowait`, ignored trailing tokens, statement requirements, control-flow restrictions (`break`, `continue`, `goto`, `return`), and `default(none)` scoping. It also checks `filter(tid)` parsing and that nested labels cannot be jumped across region boundaries. Study note: this file acts as a broad negative test for directive placement and structured-block rules; risk is that many unrelated diagnostics make it sensitive to parser recovery changes.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_num_threads_messages.cpp`
Purpose: diagnostics for `num_threads(...)` on `parallel masked`. It checks parsing, type requirements, positivity, duplicate-clause rejection, template-dependent constant evaluation (`N`), and bad expressions involving pointers or invalid identifiers. Integration role: validates one of the runtime-shaping clauses for the combined directive; risk is diagnostic differences around constant-expression evaluation in templates.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_private_messages.cpp`
Purpose: `private`-clause diagnostics for `parallel masked`, covering parsing, incomplete types, constructor accessibility, threadprivate exclusion, references, class members (`this->a`, `T::a`), and bad member expressions like `s.a`. Important symbols are template/classes `S4`-`S7`, threadprivate `h`, and namespace alias `B::x`; nested examples show interaction with outer `parallel shared/private` regions. Study note: this protects data-environment formation for scalars, objects, and current-class members; risk is mainly in nuanced member-expression acceptance.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_proc_bind_messages.cpp`
Purpose: diagnostics for `proc_bind(...)` on `parallel masked`, with OpenMP 5.0 vs 5.1 accepted keywords (`primary` added in 5.1). It checks parsing, duplicate clause rejection, and simple valid nesting of `master`, `close`, and `spread`. Integration role: version-gated Sema test for affinity policy parsing; risk is rule-set drift across OpenMP versions.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_reduction_messages.cpp`
Purpose: exhaustive reduction diagnostics for `parallel masked` across OpenMP 4.5/5.0/5.2/6.0 and multiple C++ language modes. It covers parser recovery, allowed identifiers (`+`, `*`, `min`, `max`, etc.), deprecation of `-` in newer versions, incomplete/const/threadprivate/shared items, overloaded operators, references/aliases not denoting the same object in all threads, and task reductions rejected in older modes. Integration role: major Sema conformance matrix for reduction semantics; risk is very high brittleness because version-specific wording and overload resolution details are encoded directly.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_shared_messages.cpp`
Purpose: diagnostics for `shared` on `parallel masked`. It validates parsing, legal variable kinds (including arrays, objects, consts), rejects threadprivate items, and checks conflicts with `private`/`firstprivate`, including nested propagation through enclosed `parallel masked` regions with references like `j`. Study note: this is a simpler data-sharing contract test; risk is mostly in conflict-diagnostic wording.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_target.cpp`
Purpose: offload-device-only codegen test for `parallel masked` and `parallel master` under `#pragma target` with `-fopenmp-targets=nvptx64`. Runtime dependencies and IR shape mirror the host `parallel_masked.cpp` test, confirming the same `__kmpc_masked`/`__kmpc_master` ABI is emitted for device code. Integration role: checks offload codegen path consistency; risk is ABI/lowering divergence between host and device backends.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_ast_print.cpp`
Purpose: AST-printer coverage for `parallel masked taskloop`, including `taskgroup`, `task_reduction`, `if(taskloop: ...)`, `if(parallel: ...)`, `untied`, `priority`, `grainsize`, `num_tasks`, `collapse`, `nogroup`, `reduction(task, ...)`, and `filter`. Key symbols are templated `tmain`, static `a`, and the nested loop bodies containing `cancel taskgroup` and `cancellation point taskgroup`; `CHECK` lines enforce pretty-printed canonical clause ordering and syntax. Integration role: printer/serialization regression rather than lowering; risk is formatting and clause-normalization drift.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_codegen.c`
Purpose: codegen test for the minimal C form of `#pragma omp parallel masked taskloop`. Important lowering steps are `__kmpc_fork_call`, `__kmpc_masked`, `__kmpc_taskgroup`, `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, and `__kmpc_end_masked`, proving that the construct creates a masked single-thread taskloop inside a parallel team. Integration role: validates taskloop runtime ABI wiring for the combined directive; risk is exact task descriptor layout and runtime-call sequencing.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_collapse_messages.cpp`
Purpose: diagnostics for `collapse(...)` on `parallel masked taskloop`. It checks parsing, positive integral constant-expression requirements, duplicate clauses, dependent/template expressions, required loop count after the directive, and errors when the following statement is not a canonical loop nest. Study note: this combines clause validation with loop-association counting, so failures can come from either constant evaluation or loop-structure analysis.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_final_messages.cpp`
Purpose: parser/Sema coverage for `final(...)` on `parallel masked taskloop`. It validates syntax, duplicate clause rejection, value-expression requirements, invalid identifiers, and template-dependent error recovery. Integration role: ensures task-finalization semantics are accepted only with valid scalar expressions; risk is low except for recovery wording.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_firstprivate_messages.cpp`
Purpose: `firstprivate` diagnostics for `parallel masked taskloop`, including parser errors, incomplete types, copy-ctor accessibility, threadprivate exclusion, array/object cases, allocator warnings for `omp_thread_mem_alloc`, and conflicts with loop iteration variables or enclosing `parallel reduction`. Important symbols are `S1`-`S6`, static allocator handles, and both template and non-template paths. Integration role: validates task-based firstprivate semantics, which are stricter than plain `parallel masked`; risk is subtle interplay between task and parallel data-sharing rules.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_grainsize_messages.cpp`
Purpose: diagnostics for `grainsize(...)` on `parallel masked taskloop`. It checks syntax, positivity, duplicate clause rejection, and mutual exclusivity with `num_tasks(...)`. Study note: this is a focused scheduling-clause test; risk is mainly in the clause-conflict diagnostic.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_lastprivate_messages.cpp`
Purpose: `lastprivate` diagnostics for `parallel masked taskloop`, including parsing, incomplete/const/threadprivate items, constructor and assignment accessibility, special `conditional:` syntax rejection here, allocator warnings, and interactions with outer `private`/`reduction` scopes. Important symbols are classes `S1`-`S6`, references, arrays, static members, and namespace alias `B::x`. Integration role: protects taskloop-specific final-value propagation rules; risk is high around constness and copy-assignment diagnostics.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_loop_messages.cpp`
Purpose: canonical-loop-form validation for `parallel masked taskloop` in C++ with exceptions enabled, including integer and random-access-iterator loops, condition/increment legality, step direction analysis, threadprivate/register/global iteration variables, range-for rejection, `break`/`return` restrictions, exception behavior, and `if(default(none))` data-sharing checks. Important symbols are iterator helper types `GoodIter`, `Iter0`, `Iter1`, templates `TC`/`dotest_gt`, and many expected notes tying condition polarity to required step direction. Integration role: this is the main loop-canonicalization conformance test for the directive; risk is extremely high because it encodes detailed Sema reasoning and overload resolution behavior.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_num_tasks_messages.cpp`
Purpose: diagnostics for `num_tasks(...)` on `parallel masked taskloop`. It validates parsing, positivity, duplicate-clause rejection, expression type checks, and mutual exclusivity with `grainsize(...)`. Study note: like the grainsize test, this is targeted clause validation with template and non-template coverage.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_priority_messages.cpp`
Purpose: diagnostics for `priority(...)` on `parallel masked taskloop`. It checks parsing, duplicate clauses, expression validity, and the requirement that priority be a non-negative integer value. Integration role: enforces task-priority clause semantics on the combined directive; risk is small aside from wording changes.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_private_messages.cpp`
Purpose: `private` diagnostics for `parallel masked taskloop`, covering parsing, incomplete types, constructor accessibility, threadprivate exclusion, class-member handling, namespace alias rejection, nested-region interactions, and allocator warnings for thread-memory allocation. Important symbols are `S4`-`S7`, `h`, `B::x`, and template helper `foomain`; taskloop-specific cases also ensure the body is a canonical loop. Integration role: validates private data environment construction for task-based combined directives; risk is nuanced member-expression and allocator-warning behavior.

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_reduction_messages.cpp`
Purpose: exhaustive reduction diagnostics for `parallel masked taskloop`, analogous to the plain `parallel masked` reduction test but with taskloop-specific rules. It adds task-oriented constraints like addressable reduction items (`S7` bit-field case), allocator warnings for thread-trait allocators, `nogroup` incompatibility with `reduction`, and the same broad matrix of parser recovery, allowed identifiers, version-gated operator support, incomplete/const/threadprivate/shared items, and object-identity checks. Integration role: this is a core Sema contract for taskloop reductions across OpenMP versions; risk is very high because it combines versioning, task semantics, and C++ overload/access rules in one file.
