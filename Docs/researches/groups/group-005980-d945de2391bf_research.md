## `sources/llvm-project/clang/test/OpenMP/task_default_messages.cpp`
- Purpose: negative Sema coverage for `#pragma omp task default(...)`, including parse errors, duplicate clauses, and explicit data-sharing enforcement under `default(none)` and OpenMP 5.1 `default(firstprivate|private)`.
- Important configuration: runs under both `-fopenmp` and `-fopenmp-simd`, plus explicit `-fopenmp-version=50`; `OMP51` gates the newer `default(firstprivate)` / `default(private)` checks.
- Symbols/dependencies: `x` and anonymous-namespace `y` are static storage probes; `argc` is the canonical local variable used to trigger data-sharing diagnostics.
- Integration role: validates task-clause parsing and version-gated semantics in Clang’s OpenMP front end, especially interaction between nested task regions and default data-sharing rules.
- Risks/study notes: expected text is wording-sensitive; the 5.1 branch is useful when tracing how Clang treats static variables under task defaults versus lexical nesting.

## `sources/llvm-project/clang/test/OpenMP/task_depend_messages.cpp`
- Purpose: broad negative test matrix for `task depend(...)`, covering syntax recovery, version-specific accepted keywords, locator forms, array sections/shaping, `depobj`, `iterator(...)`, and reserved locator `omp_all_memory`.
- Important configuration: `-verify` prefixes split expectations by OpenMP 4.5/5.0/5.1; same source is run for `-fopenmp` and `-fopenmp-simd`.
- Symbols/dependencies: local `vector`, incomplete `S1`, vector typedef `V`, `omp_depend_t`, lambdas, VLA-like array section syntax, and iterator declarations stress parser and semantic paths.
- Integration role: exercises OpenMP depend-clause parsing and semantic validation across standard revisions, especially addressability, section inference, iterator specifiers, and depobj typing.
- Risks/study notes: this file is very brittle to diagnostic wording and version feature changes; it is a good map of clause evolution from 4.5 to 5.1.

## `sources/llvm-project/clang/test/OpenMP/task_depend_template_call_ast_print.cpp`
- Purpose: AST-printing regression for template-dependent calls inside `depend(iterator(...), in: ...)` on a task directive.
- Important configuration: uses `-ast-print` plus a PCH round-trip; `expected-no-diagnostics` means the printed form is the assertion surface.
- Symbols/dependencies: template `vector<T>::at(long)`, templated `foo(int n)`, and `FileCheck` lines that require canonical printed spelling `iterator(int i = 0:n)`.
- Integration role: ensures parsed OpenMP clauses survive template instantiation and serialization, then print back in a stable form.
- Risks/study notes: mostly a pretty-print/serialization guard; useful when investigating AST node preservation for `OMPDependClause` with iterator variables.

## `sources/llvm-project/clang/test/OpenMP/task_final_messages.cpp`
- Purpose: negative Sema coverage for `task final(...)`, checking parse errors, duplicate clauses, invalid expressions, and template/non-template behavior.
- Important configuration: dual runs for `-fopenmp` and `-fopenmp-simd`; no version branching here.
- Symbols/dependencies: `foobool`, incomplete `S1`, template `tmain`, and malformed expressions such as assignments and duplicated tokens.
- Integration role: validates the `final` clause parser and expression semantic checks for task directives in both template and concrete contexts.
- Risks/study notes: simple but diagnostic-text sensitive; compare against `task_if_messages.cpp` and `task_priority_messages.cpp` since they intentionally mirror the same parser/error-recovery shape.

## `sources/llvm-project/clang/test/OpenMP/task_firstprivate_codegen.cpp`
- Purpose: LLVM IR codegen regression for `task firstprivate(...)` over scalars, arrays, class types, aligned locals, lambdas, blocks, and array/reference parameters.
- Important configuration: runs with normal OpenMP, `-fopenmp-simd` negative runtime checks, PCH, and feature macros `LAMBDA`, `BLOCKS`, `ARRAY`.
- Symbols/dependencies: template `S<T>` with copy ctor/dtor, global `volatile double g`, static `sivar`, generated helpers such as task entry functions, private-mapping functions, and destructor callbacks; runtime ABI calls include `__kmpc_omp_task_alloc` / `__kmpc_omp_task`.
- Integration role: checks that Clang emits correct task object layout, firstprivate copying, class construction/destruction, captured-context mapping, and special handling for lambda/block captures.
- Risks/study notes: heavily coupled to IR structure and runtime ABI details; good reference for how firstprivate lowering differs from `private` and for destructor registration on task objects.

## `sources/llvm-project/clang/test/OpenMP/task_firstprivate_messages.cpp`
- Purpose: Sema diagnostics for `task firstprivate(...)`, including parse failures, incomplete/const/threadprivate/static-member cases, constructor accessibility, uninitialized warnings, and allocator clause interaction.
- Important configuration: run under both `-fopenmp` and `-fopenmp-simd`; allocator handles are declared locally to drive `allocate(...)` diagnostics.
- Symbols/dependencies: templated `S<T>` constructor with `default(none)`, forward-declared `S1`, classes `S2`-`S5`, threadprivate globals `h` and `A::x`, and local references/arrays/statics.
- Integration role: validates firstprivate legality rules and interactions with predetermined sharing attributes and object copy semantics.
- Risks/study notes: constructor-access errors are intentionally repeated many times; this file is a compact checklist of what counts as copyable and firstprivatizable in task regions.

## `sources/llvm-project/clang/test/OpenMP/task_if_codegen.cpp`
- Purpose: IR regression for `task if(...)` and `if(task: ...)`, including immediate execution (`if0`) versus deferred task creation and combinations with `depend(...)`.
- Important configuration: tested for OpenMP 4.5 and default version, with PCH; `-fopenmp-simd` variants assert no runtime calls.
- Symbols/dependencies: `fn1`-`fn10`, global `Arg`, templated `tmain`, `gtid_test` parallel wrapper, and runtime calls `__kmpc_omp_task_begin_if0`, `__kmpc_omp_task_complete_if0`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_taskwait_deps_51`.
- Integration role: verifies codegen control flow for serialized tasks versus normal tasks, plus the dependency-aware fallback path when `if` is false.
- Risks/study notes: extremely ABI- and CFG-sensitive; useful for understanding how `if(task: ...)` lowers differently from plain `if(...)` and how dependency metadata is built.

## `sources/llvm-project/clang/test/OpenMP/task_if_messages.cpp`
- Purpose: Sema/parser coverage for `task if(...)`, including malformed expressions, duplicate `if` clauses, and directive-name modifiers such as `task:`.
- Important configuration: runs for OpenMP 4.5 and default behavior under both `-fopenmp` and `-fopenmp-simd`.
- Symbols/dependencies: template `tmain`, `foobool`, incomplete `S1`, and uninitialized local `cond` used for warning coverage.
- Integration role: checks clause grammar and the rule that a `task`-modified `if` restricts additional `if` usage on the same directive.
- Risks/study notes: pairs naturally with `task_if_codegen.cpp`; semantic differences around modifier handling are the main thing to trace in Sema.

## `sources/llvm-project/clang/test/OpenMP/task_in_reduction_codegen.cpp`
- Purpose: IR regression for `taskgroup task_reduction(...)` and `task in_reduction(...)`, including scalar, class-array, and VLA reductions plus nested taskgroups and `allocate(...)`.
- Important configuration: `-no-enable-noundef-analysis` avoids noise in IR matching; PCH and `-fopenmp-simd` negative-runtime runs are included.
- Symbols/dependencies: class `S` with ctor/copy/assignment/dtor and `operator+`; reduction helper functions `.red_init*`, `.red_comb*`, `.red_fini`; runtime APIs `__kmpc_taskgroup`, `__kmpc_taskred_init`, `__kmpc_task_reduction_get_th_data`, `__kmpc_threadprivate_cached`.
- Integration role: validates lowering of task reductions, private reduction descriptors, nested reduction scopes, and thread-local size plumbing for VLA reductions.
- Risks/study notes: one of the denser OpenMP codegen tests; especially useful for reduction descriptor layout and for class-type reduction lifecycle handling.

## `sources/llvm-project/clang/test/OpenMP/task_in_reduction_message.cpp`
- Purpose: negative/compatibility Sema coverage for `in_reduction`, including syntax errors, reduction-id validity, matching against enclosing `task_reduction`, deprecated `-` behavior, type rules, threadprivate/shared/const restrictions, and array-section inference.
- Important configuration: version-split expectations for pre-6.0, 5.2, and 6.0; duplicated across `-fopenmp` and `-fopenmp-simd`.
- Symbols/dependencies: declared allocators, custom `declare reduction(red:int:...)`, several helper classes (`S1`-`S6`), threadprivate vars, templates `tfoobar5`, and many reference/array aliases.
- Integration role: serves as the main conformance matrix for task reduction semantics on the front end.
- Risks/study notes: large and intentionally repetitive because it covers many orthogonal failure modes; use it as a guide to reduction-object eligibility and versioned operator support.

## `sources/llvm-project/clang/test/OpenMP/task_in_task_firstprivate_codegen.cpp`
- Purpose: focused regression proving a variable used inside nested tasks is firstprivatized on the outer task.
- Important configuration: normal OpenMP plus `-fopenmp-simd` negative-runtime runs; tiny IR pattern set.
- Symbols/dependencies: single local `double var`, two stacked `#pragma omp task`, and `__kmpc_omp_task_alloc` / `__kmpc_omp_task` checks on the outer task object.
- Integration role: guards capture propagation through nested task creation.
- Risks/study notes: minimal but important for default data-sharing behavior in nested explicit tasks; useful as a small reproducer when larger firstprivate tests are too noisy.

## `sources/llvm-project/clang/test/OpenMP/task_member_call_codegen.cpp`
- Purpose: IR regression for invoking a non-static member function from inside a task.
- Important configuration: checked with both legacy codegen and `-fopenmp-enable-irbuilder`; `-fopenmp-simd` ensures no runtime emission.
- Symbols/dependencies: class `a` with method `b()`, local object `d`, task private-mapping helper, and task entry calling `_ZN1a1bEv`.
- Integration role: ensures `this`/object capture is lowered correctly for task bodies and that IRBuilder and non-IRBuilder paths agree.
- Risks/study notes: helpful when debugging task captures of class objects or regressions between old CGOpenMPRuntime codegen and IRBuilder.

## `sources/llvm-project/clang/test/OpenMP/task_messages.cpp`
- Purpose: broad umbrella diagnostic test for the `task` directive itself: placement, invalid tokens, label/goto/return control flow, data-sharing defaults, nested tasks, reductions, `untied`, `mergeable`, VLA restrictions, and OpenMP 5 `detach`.
- Important configuration: version-split runs for 4.5 vs 5.0, plus `OMP51` cases, across `-fopenmp` and `-fopenmp-simd`.
- Symbols/dependencies: classes `S`/`S1`, `omp_event_handle_t`, static globals `x`/`y`, template `foo<T>`, and many nested `parallel`/`for`/`task` combinations.
- Integration role: acts as a central Sema regression suite for task-region legality, data-sharing inheritance, reduction restrictions, and new-clause compatibility.
- Risks/study notes: this is the highest-surface-area task diagnostic file; it is the best starting point for overall task semantic rules before diving into clause-specific tests.

## `sources/llvm-project/clang/test/OpenMP/task_priority_messages.cpp`
- Purpose: negative test for `task priority(...)` parsing and semantic checks.
- Important configuration: plain `-fopenmp` and `-fopenmp-simd`; no version branching.
- Symbols/dependencies: template `tmain`, incomplete `S1`, arithmetic/non-arithmetic expressions, duplicate `priority` clauses, and negative literal validation.
- Integration role: verifies clause parsing and the non-negative-integer requirement for priority expressions.
- Risks/study notes: structurally mirrors `task_final_messages.cpp` / `task_if_messages.cpp`; useful for comparing shared parser helpers across simple expression clauses.

## `sources/llvm-project/clang/test/OpenMP/task_private_codegen.cpp`
- Purpose: IR regression for `task private(...)`, contrasting private default construction against firstprivate copying for scalars, arrays, class types, lambdas, blocks, and array parameters.
- Important configuration: normal OpenMP, PCH, `LAMBDA`/`BLOCKS`/`ARRAY` modes, and `-fopenmp-simd` negative-runtime assertions.
- Symbols/dependencies: template `S<T>` with default ctor/dtor, `volatile double g`, static `sivar`, task private map helpers, destructor callbacks, and runtime task allocation APIs.
- Integration role: ensures private variables are materialized as fresh task-local storage with default initialization and proper destruction, not captured original values.
- Risks/study notes: compare directly with `task_firstprivate_codegen.cpp`; the distinguishing behavior is absence of source-value copying and presence of default construction.

## `sources/llvm-project/clang/test/OpenMP/task_private_messages.cpp`
- Purpose: Sema diagnostics for `task private(...)`, including parse errors, incomplete/const/static/threadprivate cases, constructor accessibility, sharing conflicts, and allocator warnings.
- Important configuration: allocator handle declarations are local so `allocate(...)` errors/warnings are self-contained; run under `-fopenmp` and `-fopenmp-simd`.
- Symbols/dependencies: forward-declared `S1`, classes `S2`-`S5`, threadprivate globals `threadvar` and `A::x`, VLA parameter `b[n]`, local refs/statics.
- Integration role: validates what objects may be privatized in a task and how private conflicts with `shared` / `firstprivate`.
- Risks/study notes: complements `task_firstprivate_messages.cpp`; the key semantic distinction is const-object and default-construction legality.

## `sources/llvm-project/clang/test/OpenMP/task_shared_messages.cpp`
- Purpose: Sema diagnostics for `task shared(...)`, mainly parser coverage and illegal shared references to threadprivate/thread-local or conflicting private/firstprivate vars.
- Important configuration: simple dual run for `-fopenmp` and `-fopenmp-simd`.
- Symbols/dependencies: incomplete `S1`, const objects/arrays, classes `S2`-`S5`, threadprivate `h` and `A::x`, plus `parallel private/firstprivate` contexts for conflict testing.
- Integration role: covers the least restrictive data-sharing clause and its remaining constraints, especially cross-region sharing-state conflicts.
- Risks/study notes: smaller than private/firstprivate tests because most objects are shareable; good baseline when reasoning about predetermined shared behavior.

## `sources/llvm-project/clang/test/OpenMP/task_target_device_codegen.c`
- Purpose: C codegen regression for a `target device(t)` nested inside a `task`, ensuring device expression capture survives task lowering.
- Important configuration: normal OpenMP with PCH; `-fopenmp-simd` checks that no runtime/offloading calls remain in SIMD-only mode.
- Symbols/dependencies: local `int t`, generated offloading entry `__omp_offloading_*`, task private map helper, and task runtime calls.
- Integration role: validates interaction between task capture lowering and target-device expression handling in C mode.
- Risks/study notes: small but ABI-sensitive; useful when tracking capture bugs spanning OpenMP tasking and target offload paths.

## `sources/llvm-project/clang/test/OpenMP/task_threadset_messages.cpp`
- Purpose: versioned diagnostic coverage for the OpenMP 6.0 `threadset(...)` clause on `task` and `taskloop`.
- Important configuration: `OMP60` enables positive/negative 6.0 tests; older versions assert `unexpected OpenMP clause` errors; duplicated for `-fopenmp` and `-fopenmp-simd`.
- Symbols/dependencies: `ComplexStruct`, templated `TemplateClass<T>`, valid enumerants `omp_pool` and `omp_team`, and invalid-argument forms.
- Integration role: verifies parser acceptance, allowed enumerants, and version gating for new 6.0 task/threadset syntax.
- Risks/study notes: primarily a parser/feature-gating test; useful when auditing how new OpenMP 6 clauses are introduced with old-version rejection.

## `sources/llvm-project/clang/test/OpenMP/task_transparent_messages.cpp`
- Purpose: versioned diagnostics for OpenMP 6.0 `transparent(...)` on `task` and `taskloop`, including bad identifiers, wrong types, empty/multi-arg forms, and unsupported-version behavior.
- Important configuration: `OMP60` branch expects clause-specific semantic errors; pre-6.0 branches expect unknown-clause plus undeclared-identifier diagnostics.
- Symbols/dependencies: declared `omp_impex_t` and constants `omp_not_impex`, `omp_import`, `omp_export`, `omp_impex`; locals `x`, `ptr`, `arr`, and invalid identifier `omp_not_import`.
- Integration role: guards the front-end parser and semantic checker for the new transparent/impex model.
- Risks/study notes: the typedefs intentionally make the named constants non-integral pointers, so some diagnostics are about expression type rather than enum spelling; keep that distinction in mind.

## `sources/llvm-project/clang/test/OpenMP/task_transparent_serialization.cpp`
- Purpose: AST/PCH serialization regression for `transparent(...)` clauses on `task` and `taskloop`, including nested tasks and implicit firstprivate interactions.
- Important configuration: emits PCH and then `-ast-dump-all`; `FileCheck` matches `OMPTransparentClause` nodes and nearby `OMPFirstprivateClause` captures.
- Symbols/dependencies: same `omp_impex_t` constants as the messages test, `TransparentTemplate<T>`, and helper functions `TestTaskTransparent*`.
- Integration role: ensures transparent-clause expressions, capture flags (`refers_to_enclosing_variable_or_capture`), and nested-task firstprivate side effects persist through serialization.
- Risks/study notes: this is the best file for understanding the AST model of `transparent`; the later functions explicitly document how enclosing tasks gain implicit firstprivate captures.
