## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_loop_messages.cpp`
Purpose: semantic negative/positive test for `#pragma omp masked taskloop simd` loop canonicalization, iterator support, control-flow restrictions, and version-gated OpenMP 4.5 vs 5.x diagnostics. It drives `clang_cc1` with both `-fopenmp` and `-fopenmp-simd`, plus `-verify=expected,omp4/omp5`.
Important symbols/configuration: `test_iteration_spaces`, custom iterator types (`Iter0`, `Iter1`, `GoodIter`), templates `TC`/`dotest_gt`, `threadprivate(sii)`, and many `expected-error`/`expected-note` annotations keyed to exact parser/Sema messages. It also checks SIMD-region restrictions on `break`, `try`, `throw`, and `return`.
Dependencies/integration: depends on Clang OpenMP Sema canonical-loop analysis, iterator-difference computation, predetermined data-sharing rules, and version-specific condition grammar (`!=` only accepted in newer OpenMP). It also exercises interaction with C++ overload resolution and template instantiation notes.
Risks/study notes: very brittle to wording or spec-interpretation changes; iterator/operator tests are especially sensitive because failures can come from either OpenMP checks or ordinary C++ overload resolution. Useful as the broadest “loop form contract” reference for masked taskloop SIMD.

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_num_tasks_messages.cpp`
Purpose: parser/Sema coverage for the `num_tasks(...)` clause on `masked taskloop simd`. It validates syntax, expression parsing, duplicate-clause rejection, positivity checks, and exclusivity with `grainsize`.
Important symbols/configuration: templated `tmain`, plain `main`, `foobool`, forward-declared `S1`, and paired `-fopenmp` / `-fopenmp-simd` `-verify` runs. Expected diagnostics cover malformed parentheses, non-value names, extra tokens, and zero/negative values.
Dependencies/integration: exercises clause parsing before loop lowering, plus semantic constant/value validation and clause-conflict logic. Template instantiations ensure the same checks work in dependent contexts.
Risks/study notes: mostly grammar-driven; message churn or clause-conflict wording changes will break it. It is a narrow clause-focused companion to broader taskloop tests.

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_priority_messages.cpp`
Purpose: validates `priority(...)` handling for `masked taskloop simd`, covering syntax, duplicate-clause errors, and non-negative integer requirements. Unlike `num_tasks`, zero is allowed and explicitly covered.
Important symbols/configuration: `tmain`, `main`, `foobool`, `S1`, and `-verify` runs under both OpenMP frontends. Tests malformed clause tokens, non-value type names, extra trailing tokens, and `priority(-1)` rejection.
Dependencies/integration: targets OpenMP clause parser plus semantic type/value checking for task priority expressions. It also confirms consistent behavior in template and non-template code.
Risks/study notes: low algorithmic complexity but high sensitivity to exact diagnostic text. Good reference when changing clause parsing shared between `task`, `taskloop`, and masked-taskloop variants.

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_private_messages.cpp`
Purpose: tests `private(...)` semantics on `masked taskloop simd`, including class members, incomplete types, `threadprivate` variables, references, allocation clauses, and constructor accessibility. It mixes positive and negative cases across templates and class methods.
Important symbols/configuration: OpenMP allocator handle declarations, classes `S1`-`S7`, `threadprivate(h)`, namespace aliasing via `B::x`, and template `foomain`. Member tests distinguish valid `private(this->a)` from invalid `private(s.a)` in current-class contexts.
Dependencies/integration: relies on OpenMP data-sharing analysis, C++ access control, incomplete-type checks, allocator-clause parsing, and threadprivate detection across namespaces/inheritance. The `allocate(omp_thread_mem_alloc: ...)` warning checks directive-specific allocator semantics.
Risks/study notes: this is a dense interaction test where failures can originate from C++ lookup/access rules rather than OpenMP alone. Especially useful for understanding how Sema treats member expressions and predetermined attributes on taskloop-simd constructs.

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_reduction_messages.cpp`
Purpose: exhaustive reduction-clause diagnostics for `masked taskloop simd` across OpenMP 4.5, 5.0, 5.2, and 6.0. It covers operator legality, const/incomplete/shared/threadprivate restrictions, reduction-object identity, allocator interaction, and versioned deprecation/removal of `-` reductions.
Important symbols/configuration: allocator handles, helper functions `xxx`/`foobar`, classes `S1`-`S7`, threadprivate `h`, templated `tmain`, and many version-tagged `omp45/50/52/60` expectations. It also tests `nogroup` incompatibility and invalid `task` modifier use on SIMD constructs.
Dependencies/integration: spans parser, Sema reduction-type validation, predetermined-sharing analysis, overload/operator lookup, and version-specific OpenMP feature policy. The test also uses normal uninitialized-variable warnings as a side check on reduction capture semantics.
Risks/study notes: highly coupled to spec-version behavior and exact diagnostic ordering; minor reduction-rule changes can cascade through many expectations. This file is the main semantic map for reduction restrictions on masked taskloop SIMD.

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_safelen_messages.cpp`
Purpose: clause-specific diagnostics for `safelen(...)` on `masked taskloop simd`. It checks parsing, integral-constant-expression enforcement, positivity, duplicates, and malformed non-loop follow-ups.
Important symbols/configuration: templated `tmain<T,S,N,ST>`, `foobool`, forward-declared `S1`, and C++98/C++11 run matrix under both `-fopenmp` and `-fopenmp-simd`. Template parameters intentionally create dependent and negative values (`N`, `ST`) to test constant evaluation and strict positivity.
Dependencies/integration: exercises OpenMP clause parsing plus C++ constant-expression machinery, with language-version differences in diagnostics for invalid expression types. It also checks that a malformed pragma still enforces “statement must be a for loop”.
Risks/study notes: diagnostic differences between C++98 and C++11 are intentional, so refactors around constexpr evaluation can break expected text. This is a compact reference for simd-lane safety clause validation.

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_simdlen_messages.cpp`
Purpose: same test shape as `safelen`, but for `simdlen(...)` on `masked taskloop simd`. It verifies syntax, constant-expression requirements, strictly positive values, duplicates, and recovery behavior.
Important symbols/configuration: same templated `tmain<T,S,N,ST>` structure, `foobool`, `S1`, and C++98/C++11 plus `-fopenmp`/`-fopenmp-simd` permutations. Cases mirror `safelen` to keep clause behavior aligned.
Dependencies/integration: depends on shared OpenMP clause parser/validator for SIMD length clauses and C++ constant-expression diagnostics. It also checks parser recovery on nested malformed `simdlen(simdlen(...`.
Risks/study notes: valuable as a regression pair with `safelen`; divergence between the two usually means clause-specific logic drift. Mostly text-brittle rather than algorithmically deep.

## `sources/llvm-project/clang/test/OpenMP/master_ast_print.cpp`
Purpose: AST-printing round-trip test for `#pragma omp master`. It ensures printed source preserves the directive structure through direct parse and PCH reload.
Important symbols/configuration: `main`, static `a`, nested `#pragma omp parallel` then `#pragma omp master`, and `FileCheck` assertions on the pretty-printed output. Runs under both `-fopenmp` and `-fopenmp-simd`.
Dependencies/integration: covers AST serialization/deserialization and `StmtPrinter` behavior for the master directive. The PCH passes ensure no printing regressions after AST persistence.
Risks/study notes: simple but brittle to formatting changes in AST printing. Good minimal reference for expected canonical printed spelling of `master` regions.

## `sources/llvm-project/clang/test/OpenMP/master_codegen.cpp`
Purpose: LLVM IR codegen test for `#pragma omp master`, including normal codegen, IRBuilder path, PCH reuse, and `-fopenmp-simd` no-runtime behavior. It checks both basic control flow and EH termination paths.
Important symbols/configuration: `foo()` may throw, `main`, lambda cases, `parallel_master`, and FileCheck prefixes `ALL`, `NORMAL`, `IRBUILDER`, `TERM_DEBUG`, `SIMD-ONLY0`. Key runtime calls are `__kmpc_global_thread_num`, `__kmpc_master`, and `__kmpc_end_master`.
Dependencies/integration: validates CGOpenMPRuntime lowering, debug locations, exception-cleanup emission, and the distinction between full OpenMP and SIMD-only modes. Lambda cases ensure capture contexts do not suppress master lowering.
Risks/study notes: very sensitive to IR shape, branch layout, and debug metadata placement. Use it when touching master-region lowering or IRBuilder/non-IRBuilder parity.

## `sources/llvm-project/clang/test/OpenMP/master_messages.cpp`
Purpose: semantic diagnostics for the plain `master` directive. It covers unsupported clauses, extra-token recovery, required statement presence, illegal close nesting, and structured-block jump restrictions.
Important symbols/configuration: `xxx` checks uninitialized warning propagation inside master; `main` checks nesting inside `for`, `sections`, `single`, and ordered loops; `foo()` checks `goto` into/out of structured blocks. Both `-fopenmp` and `-fopenmp-simd` are used.
Dependencies/integration: exercises OpenMP region nesting rules, structured block constraints, directive clause validation, and regular C/C++ control-flow diagnostics annotated with OpenMP notes. It is mostly Sema-only.
Risks/study notes: jump diagnostics combine generic structured-block rules with OpenMP-specific notes, so reordering diagnostics may break the test. This is the basic rulebook for where `master` may appear.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_ast_print.cpp`
Purpose: AST-printing round-trip test for `#pragma omp master taskloop` with many clauses. It ensures pretty-printing preserves clause order/spelling and nested cancel/cancellation-point directives.
Important symbols/configuration: templated `tmain`, non-template `main`, `taskgroup task_reduction`, `if(taskloop: ...)`, `priority`, `grainsize`, `num_tasks`, `reduction`, `in_reduction`, `allocate`, `collapse`, `mergeable`, and `nogroup`. FileCheck compares the printed pragma lines closely.
Dependencies/integration: covers OpenMP AST construction, printing, and PCH stability for master-taskloop directives and associated clause AST nodes. It also touches taskgroup-associated directives nested in loop bodies.
Risks/study notes: clause ordering and whitespace normalization are the main brittleness points. Useful as a concise catalog of accepted master-taskloop surface syntax.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_codegen.cpp`
Purpose: codegen coverage for `master taskloop`, including default taskgroup behavior, `nogroup`, `priority`, `grainsize`, `num_tasks`, `collapse`, cancellation, and construction-time use inside a class constructor. It also asserts that SIMD-only mode emits no OpenMP runtime.
Important symbols/configuration: `main`, struct `S`, and FileCheck patterns around `__kmpc_master`, `__kmpc_taskgroup`, `__kmpc_omp_task_alloc`, and `__kmpc_taskloop`. Helper task entry functions (`TASK1`-`TASK4`, `TASK_CANCEL`) are checked for loop-bound unpacking and cancellation flow.
Dependencies/integration: validates CGOpenMPRuntime taskloop lowering, task descriptor layout, bounds/step packing, and cancellation runtime calls. The constructor case shows master-taskloop emission outside ordinary function scope.
Risks/study notes: highly sensitive to task descriptor field order and runtime ABI expectations. This is the core runtime-lowering test for master-taskloop semantics.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_collapse_messages.cpp`
Purpose: clause diagnostics for `collapse(...)` on `master taskloop`. It verifies syntax, integral constant expression requirements, positivity, duplicate-clause rejection, and the required number of immediately following loops.
Important symbols/configuration: templated `tmain<T,S,N,ST>` and non-template `main`, with `foobool`, `S1`, and both language-standard variants. Several tests explicitly expect “expected N for loops” notes/errors tied to the `collapse` value.
Dependencies/integration: combines clause parsing and constant evaluation with loop-nest shape validation in OpenMP Sema. Recovery tests ensure malformed clauses still produce structurally meaningful errors.
Risks/study notes: useful when changing collapsed-loop counting or parser recovery. A lot of value is in the note/error pairing that threads the collapse count into the follow-up diagnostic.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_final_messages.cpp`
Purpose: parser/Sema checks for `final(...)` on `master taskloop`. It focuses on syntax, duplicate detection, valid expression parsing, and type/value name discrimination.
Important symbols/configuration: templated `tmain`, plain `main`, `foobool`, `S1`, and malformed cases like `final(if (tmain(...` to test parser recovery. No value-range rule is checked here because `final` takes a general scalar expression.
Dependencies/integration: exercises clause parsing shared with task constructs and confirms consistent handling in dependent contexts. The test is intentionally narrow and message-centric.
Risks/study notes: low semantic breadth, high parser-text brittleness. Best treated as a grammar regression test.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_firstprivate_codegen.cpp`
Purpose: LLVM IR codegen test for `firstprivate` capture/copy behavior on `master taskloop`, including scalars, arrays, class types with copy constructors/destructors, globals/statics, lambdas, blocks, VLAs, and duplication helpers. SIMD-only mode must not call OpenMP runtime.
Important symbols/configuration: template `S<T>`, `tmain<T>()`, `main`, `g`, `sivar`, and FileCheck assertions for task allocation, shared capture structs, private storage layout, copy constructors, memcpy of arrays, destructor callbacks, map functions, and duplication helpers (`MAIN_DUP`, `TMAIN_DUP`). `ARRAY`, `LAMBDA`, and `BLOCKS` configurations cover specialized lowering paths.
Dependencies/integration: deeply exercises CGOpenMPRuntime taskloop private-capture ABI, C++ object lifetime codegen, lambda/block capture lowering, and task duplication support. It also checks alignment preservation for `t_var`.
Risks/study notes: one of the most ABI-sensitive tests in this set; small changes in private-layout packing or destructor strategy will break it. Use it when modifying firstprivate lowering or task-private mapping.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_firstprivate_messages.cpp`
Purpose: semantic diagnostics for `firstprivate(...)` on `master taskloop`. It covers syntax, incomplete/non-copyable/private-copy-ctor types, threadprivate variables, references, arrays, clause conflicts, loop-variable restrictions, and allocator warnings.
Important symbols/configuration: allocator handle declarations, helper `xxx`, classes `S1`-`S6`, `threadprivate(h)`, namespace alias `B::x`, templated `foomain<S4,S5>`, and both nested parallel and standalone cases. Positive cases confirm allowed treatment of arrays, statics, and shared variables.
Dependencies/integration: relies on OpenMP data-sharing analysis, C++ copy-constructor accessibility/overload resolution, clause-conflict checking, and directive-specific allocator semantics. It also checks task/parallel interaction when a variable is already in a reduction clause.
Risks/study notes: failures can stem from ordinary C++ copy semantics just as much as OpenMP logic. This is the semantic counterpart to the heavy firstprivate codegen test above.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_grainsize_messages.cpp`
Purpose: parser/Sema diagnostics for `grainsize(...)` on `master taskloop`. It verifies clause syntax, duplicate rejection, positivity, type/value parsing, and mutual exclusion with `num_tasks`.
Important symbols/configuration: templated `tmain`, `main`, `foobool`, `S1`, and OpenMP 5.0/5.1 run variants plus SIMD frontend. Test cases mirror the `num_tasks` suite to ensure consistent taskloop-clause behavior.
Dependencies/integration: targets clause parsing and semantic validation in taskloop-specific OpenMP Sema. Template coverage ensures dependent-expression handling remains stable.
Risks/study notes: mostly grammar and wording sensitive. Helpful as the direct pair to `master_taskloop_num_tasks`-style behavior, though here the mutual-exclusion direction is anchored on `grainsize`.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_in_reduction_codegen.cpp`
Purpose: IR-level validation of `master taskloop in_reduction(...)` lowering inside nested `taskgroup task_reduction(...)` regions, including scalar, float, class-array, and VLA reductions. It checks runtime setup, reduction descriptors, combiner/init/fini helpers, threadprivate-cached VLA sizing, and task-private reduction mapping.
Important symbols/configuration: class `S`, `main`, nested taskgroups, parallel/master taskloop nesting, and large autogenerated `CHECK1` assertions from `update_cc_test_checks.py`. Key runtime interactions include `__kmpc_taskred_init`, `__kmpc_task_reduction_get_th_data`, `__kmpc_taskgroup`, `__kmpc_master`, and `__kmpc_taskloop`.
Dependencies/integration: covers the full ABI path for task reductions on taskloop tasks, including generated reduction helper functions for scalars, arrays, class objects, and VLAs. It is one of the strongest integration tests between OpenMP semantics and runtime codegen.
Risks/study notes: extremely brittle due to autogenerated exact IR checks and helper naming/layout assumptions. Any change to reduction descriptor packing, helper emission, or task-private map shape will surface here.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_in_reduction_messages.cpp`
Purpose: semantic diagnostics for `in_reduction(...)` on `master taskloop`, including syntax, operator legality across OpenMP 5.1/5.2/6.0, matching against enclosing `task_reduction`, object identity across threads, and type restrictions. It also covers allocator warnings and threadprivate/shared/const restrictions.
Important symbols/configuration: `foobar*` helpers test matching/mismatching reduction operators and custom `declare reduction(red:int:...)`; classes `S1`-`S6`; threadprivate `h` and `B::x`; templated `tmain<T>`; and version-tagged `omp51/52/60` diagnostics. Negative cases intentionally omit enclosing `taskgroup` reductions or mismatch reduction operations.
Dependencies/integration: exercises parser, reduction-identifier resolution, taskgroup/taskloop linkage rules, C++ operator overload lookup, and version-specific policy for `-` reductions. It also validates that `in_reduction` items reference the same object in all threads.
Risks/study notes: semantically dense and version-sensitive, especially around deprecated/removed minus reductions and matching against enclosing `task_reduction`. This is the main Sema reference for `in_reduction` on master-taskloop.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_lastprivate_codegen.cpp`
Purpose: LLVM IR codegen test for `lastprivate` on `master taskloop`, including scalar/class/array captures, statics/globals, lambdas, blocks, VLAs, and loop-iteration-variable handling. It checks both private storage creation and write-back of the final iteration’s values to original variables.
Important symbols/configuration: template `S<T>`, `tmain<T>()`, `main`, `g`, `sivar`, and conditional sections `LAMBDA`, `BLOCKS`, `ARRAY`, `LOOP`. FileCheck focuses on task allocation, capture structs containing original destinations, private map helpers, duplication functions, last-iteration detection, memcpy/copy-back, and destructor emission.
Dependencies/integration: validates lastprivate lowering in CGOpenMPRuntime, especially the extra state needed to decide when to publish private copies back to shared/original storage. It also covers interaction with class construction/destruction and nontrivial array objects.
Risks/study notes: ABI- and control-flow-sensitive, especially around last-iteration bookkeeping and copy-back order. Paired with the firstprivate codegen test, it gives a clear picture of taskloop private-lifetime lowering differences.
