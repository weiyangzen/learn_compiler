## `sources/llvm-project/clang/test/OpenMP/parallel_for_collapse_messages.cpp`
Purpose: negative parser/semantic test for `#pragma omp parallel for collapse(...)` under both `-fopenmp` and `-fopenmp-simd`, across pre-C++11 and C++11 modes. It checks syntax recovery, integral-constant-expression rules, positivity, duplicate clause rejection, and required loop-nest depth.

Important symbols/configuration: `tmain<T,S,N,ST>` exercises template-dependent cases; `foobool`, forward-declared `S1`, and `N/ST` drive non-constant, invalid-type, and non-positive diagnostics. `expected-error/note/warning` annotations are the oracle.

Dependencies/integration: depends on Clang’s OpenMP clause parser, constant-expression evaluation, template instantiation diagnostics, and loop association logic for collapsed `parallel for`.

Risks/study notes: many cases intentionally combine malformed pragma text with later loop-shape errors, so diagnostic ordering matters. Good file for studying how Clang distinguishes parse errors from semantic “expected N loops” checks.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_copyin_messages.cpp`
Purpose: semantic diagnostics for `copyin(...)` on `parallel for`, especially threadprivate eligibility and assignability.

Important symbols/configuration: threadprivate globals `h`, `k`, `l`, `m`, namespace variable `A::x`, static template member `ST<int>::s`, and classes `S2`..`S5` with differing assignment accessibility. `copyin(l)` and `copyin(m)` probe private `operator=` access; `copyin(i)` and `copyin(ST<int>::s, B::x)` probe non-threadprivate rejection.

Dependencies/integration: exercises OpenMP data-sharing analysis, `threadprivate` lookup across namespaces, and C++ access checking during implicit copyin assignment.

Risks/study notes: this is mostly semantic, not parser-heavy. The namespace alias case (`B::x`) is useful for studying name lookup versus storage-class eligibility.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_default_messages.cpp`
Purpose: validates `default(...)` handling on `parallel for`, including OpenMP 5.0 vs 5.1 behavior for `private` and `firstprivate`.

Important symbols/configuration: RUN lines switch `-fopenmp-version=50` and `-DOMP51`; `x` and anonymous-namespace `y` are used to show explicit data-sharing requirements. Tests duplicate `default` clauses, malformed spellings, and nesting with outer `parallel default(none)`.

Dependencies/integration: depends on version-gated clause parsing plus data-sharing inference across nested `parallel` and `parallel for` regions.

Risks/study notes: the `OMP51` block is the main version-sensitive part; it documents that newer `default(firstprivate/private)` forms still force explicit treatment of static storage variables.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_firstprivate_messages.cpp`
Purpose: broad diagnostic coverage for `firstprivate(...)`, including parser errors, incomplete types, inaccessible copy constructors, threadprivate exclusion, loop-variable conflicts, and uninitialized-value warnings.

Important symbols/configuration: `xxx` checks warning propagation for uninitialized `fp`; classes `S1`..`S6` model incomplete, const, private-copy, and copyable cases; `h` and `A::x` are `threadprivate`; `foomain<S4,S5>` adds template-instantiated failures. Also mixes `firstprivate` with `allocate`, `lastprivate`, and outer `parallel` attributes.

Dependencies/integration: exercises OpenMP semantic checks plus ordinary C++ copy-constructor access control and reference/object identity tracking (`j`, `i`, loop vars).

Risks/study notes: this file is dense and intentionally overlaps multiple diagnostics on one line. Useful for understanding predetermined-private loop indices and why `threadprivate` variables cannot also be `firstprivate`.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_if_messages.cpp`
Purpose: parser and semantic coverage for `if(...)` on `parallel for`, including OpenMP 4.5/5.x support for directive-name modifiers.

Important symbols/configuration: RUN lines include `-fopenmp-version=45` and default mode. `xxx` checks uninitialized condition warnings. `tmain<T,S>` and `main` probe plain `if(expr)`, duplicate `if` clauses, invalid name modifiers (`for:`), allowed `parallel:` modifier, bad value expressions, and malformed tokens.

Dependencies/integration: depends on clause parsing, expression typing, and version-sensitive support for `if(parallel: ...)` on composite directives.

Risks/study notes: the distinction between plain `if(...)`, `if(parallel: ...)`, and illegal second `if` clauses is the core behavior to track.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_lastprivate_conditional.cpp`
Purpose: codegen test for OpenMP 5 `lastprivate(conditional: a)` on `parallel for`, including nested `reduction`, `atomic`, and inner `parallel` constructs that can update the candidate lastprivate value.

Important symbols/configuration: built with `-emit-llvm`; `FileCheck` asserts creation of a synthetic lastprivate-conditional struct, critical sections guarding “latest iteration wins” state, and final writeback after barrier. `OMP5` gates the feature; `HEADER` supports PCH round-trips.

Dependencies/integration: depends on OpenMP runtime calls such as `__kmpc_fork_call`, `__kmpc_for_static_init_4`, critical regions, atomics, and lastprivate lowering state.

Risks/study notes: this is ABI/codegen sensitive. The checks show that conditional lastprivate is tracked via separate “seen/value” state and iteration-order metadata, not by a simple scalar assignment.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_lastprivate_messages.cpp`
Purpose: diagnostic test for `lastprivate(...)`, including OpenMP 4.5 vs 5.0 handling of the `conditional:` modifier.

Important symbols/configuration: RUN lines use `verify=expected,omp45/omp50`; classes `S1`..`S6` model incomplete types, private constructors/assignment, const objects, and mutable-field cases. `foomain` and `main` probe malformed clauses, `conditional:` syntax, const restrictions, shared/threadprivate conflicts, reference aliasing, and interactions with `firstprivate`.

Dependencies/integration: exercises parser branches for modifier syntax and semantic rules for writeback capability, type completeness, and predetermined/private/shared status.

Risks/study notes: version split is central: in 4.5, `conditional` is just bad syntax; in 5.0 it is recognized and then semantically checked. Const arrays/objects are a recurring edge case.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_linear_codegen.cpp`
Purpose: LLVM IR codegen test for `linear(...)` lowering on `parallel for`, including pointer and scalar linear vars, template instantiations, lambdas, and blocks.

Important symbols/configuration: `S<T>` provides default construction/destruction so FileCheck can validate initialization; `main` and `tmain<int>` use `linear(pvar, lvar : step)`; `LAMBDA` and `BLOCKS` change capture/lowering shape. FileCheck asserts saved linear starts, per-iteration recomputation, and last-iteration publish-back.

Dependencies/integration: depends on OpenMP runtime loop lowering plus C++ ABI details for constructors, lambdas, and Apple blocks. `-fopenmp-simd` uses implicit non-runtime checks.

Risks/study notes: good reference for how linear vars are represented in outlined functions: original start value is captured, each iteration computes `start + iv*step`, and the last iteration publishes updated state back.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_linear_messages.cpp`
Purpose: parser/semantic diagnostics for `linear(...)`, including OpenMP 5.2 `step(...)` syntax.

Important symbols/configuration: `xxx` validates uninitialized step/value warnings. `test_linear_colons` focuses on parser ambiguity around `:` versus `::`; `test_template` and `test_warn<0>` exercise type restrictions and zero-step warnings. `foomain`/`main` cover incomplete types, non-integral/non-pointer items, threadprivate exclusion, references, and OMP52 multiple-step diagnostics.

Dependencies/integration: exercises clause parser, name lookup, constant-step evaluation, and version-gated `step(...)` syntax.

Risks/study notes: colon parsing around nested names is the most subtle part. The file is useful for distinguishing grammar errors from semantic “linear variable type” failures.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_loop_messages.cpp`
Purpose: exhaustive canonical-loop-form diagnostic test for `parallel for`, including integer loops, pointer/random-access-iterator loops, control-flow restrictions, template-dependent step analysis, and version differences between OpenMP 4 and 5.

Important symbols/configuration: `test_iteration_spaces`, `test_with_random_access_iterator`, `TC<IT,ST>`, `dotest_gt`, `test_loop_break`, and `test_loop_eh` each target a specific rule family. Custom iterator classes (`GoodIter`, `Iter0`, `Iter1`) force overload-resolution and iteration-count calculation paths.

Dependencies/integration: heavily exercises SemaOpenMP canonical loop recognition, iterator arithmetic checks, step-sign analysis, data-sharing rules for loop vars, and structured-block enforcement (`break`, `return`, exceptions).

Risks/study notes: one of the highest-value semantic tests here. The iterator sections show that OpenMP loop legality is tied to calculable iteration space, not just syntactic `for` shape.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_messages.cpp`
Purpose: general directive-level diagnostic coverage for `#pragma omp parallel for`, including unexpected top-level use, junk trailing tokens, protected-scope control flow, `default(none)`, ordered/order clauses, and OpenMP 4.5/5.x differences.

Important symbols/configuration: top-level pragma before any function ensures “unexpected directive” is diagnosed; `main` contains goto/return/break misuse; `test_ordered` covers duplicate `ordered` and `order(concurrent)` parsing with versioned expectations.

Dependencies/integration: touches pragma parsing, structured block rules, clause multiplicity checks, and version-aware support for `order`.

Risks/study notes: useful umbrella file for directive framing behavior, but less deep than clause-specific files. The `order` section documents evolving spec support.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_misc_messages.c`
Purpose: C-language analogue of basic `parallel for` diagnostics, with emphasis on malformed clauses and protected-scope control flow.

Important symbols/configuration: plain C file tests unexpected directives, missing `for` statements after pragma, illegal `goto`/`return` across region boundaries, and basic clause parsing for `collapse`, `private`, `lastprivate`, `firstprivate`.

Dependencies/integration: exercises C-mode parser/semantic behavior rather than C++-specific access/type rules.

Risks/study notes: valuable for separating language-independent OpenMP diagnostics from C++-only behavior. The nested `omp for reduction` under `parallel for collapse(2)` also checks region nesting diagnostics.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_num_threads_messages.cpp`
Purpose: diagnostics for `num_threads(...)` on `parallel for`.

Important symbols/configuration: `tmain<T,S,N>` and `main` check malformed syntax, non-integral expressions (`char *`), duplicate clauses, bad identifiers (`S`, `S1`), side-effect expressions, and non-positive constant template arguments.

Dependencies/integration: depends on clause parser and scalar/integral semantic checks for thread-count expressions.

Risks/study notes: comparatively narrow file; main interest is that `num_threads` accepts runtime expressions but still requires integral/unscoped-enum type and positive constant values when the expression is manifestly constant.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_ordered_messages.cpp`
Purpose: parser/semantic diagnostics for `ordered` on `parallel for`, including plain `ordered` and `ordered(n)` forms.

Important symbols/configuration: `tmain<T,S,N,ST>` and `main` mirror the `collapse` test structure: malformed syntax, integral-constant-expression requirements, positivity, duplicate clause rejection, invalid types, and required loop-nest depth when `ordered(n)` is used.

Dependencies/integration: exercises the OpenMP ordered-clause parser plus semantic linkage between ordered depth and associated loops.

Risks/study notes: very similar to the `collapse` test, but for ordered semantics. Good for comparing how depth-carrying clauses reuse loop-count validation.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_private_messages.cpp`
Purpose: diagnostics for `private(...)`, including parser errors, incomplete types, inaccessible default constructors, threadprivate exclusion, member-expression restrictions, and nesting interactions.

Important symbols/configuration: classes `S4`..`S7` intentionally place `private(a)`, `private(this->a)`, and invalid `private(s.a)` inside methods/operators. `foomain` and `main` cover ordinary variables, references, threadprivate globals, `nowait` rejection, and template instantiation notes.

Dependencies/integration: combines OpenMP data-sharing analysis with C++ object construction rules and special handling for data members of the current class.

Risks/study notes: member-name acceptance is subtle: current-object members are allowed, arbitrary foreign-object members are not. This file is the best reference in the set for that distinction.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_proc_bind_messages.cpp`
Purpose: diagnostic coverage for `proc_bind(...)` on `parallel for`, with OpenMP 5.0 vs 5.1 acceptance of `primary`.

Important symbols/configuration: RUN lines use `verify=omp50,omp51`; tests malformed syntax, duplicate `proc_bind`, invalid identifiers, and valid `master/close/spread` usage, plus `primary` in 5.1 expectations.

Dependencies/integration: depends on versioned enum-like clause parsing and duplicate-clause enforcement.

Risks/study notes: small but version-sensitive. Main takeaway is the accepted keyword set changed across spec versions.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_reduction_messages.cpp`
Purpose: large semantic/parser test for `reduction(...)` on `parallel for`, spanning classic operators, `min/max`, `inscan`, task reductions, newer `original(...)` modifiers, overload resolution, const/threadprivate restrictions, and reference/object-identity rules.

Important symbols/configuration: `xxx` checks uninitialized reductions; `foobar` tests reference reductions; classes `S1`..`S6` model incomplete types, inaccessible operators/constructors, user-defined conversions, and shared statics. `tmain<T>` and `main` cover malformed syntax, wrong identifiers, const-qualified items, array/section forms, threadprivate variables, duplicate appearances, nested `parallel` attribute interactions, `scan inclusive/exclusive`, and `_OPENMP >= 202411` feature gates for `original(private/shared)`.

Dependencies/integration: exercises nearly every reduction semantic path in Clang: parser, operator lookup, user-defined type support, task/inscan lowering preconditions, object identity across threads, and spec-version diagnostics.

Risks/study notes: this is one of the densest OpenMP semantic tests in Clang. Diagnostic overlap is heavy; when reading it, group cases by reduction kind rather than line order.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_reduction_task_codegen.cpp`
Purpose: LLVM IR codegen test for `reduction(task, +: argc, argv[0:10][0:argc])` combined with inner `task in_reduction(...)`.

Important symbols/configuration: FileCheck asserts task-reduction descriptor construction, firstprivate copies of scalar and array-section operands, VLA-sized temporary buffers for `argv` slices, calls to `__kmpc_taskred_modifier_init/fini`, task allocation/entry setup, and final reduction combine functions `.red_init*` / `.red_comb*`.

Dependencies/integration: depends on OpenMP runtime task-reduction ABI, array-section lowering, outlined task functions, and stack-save/restore around dynamic temporary buffers.

Risks/study notes: highly ABI-sensitive. This file is the clearest local reference for how Clang lowers task reductions on array sections, including per-task private mapping.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_scan_codegen.cpp`
Purpose: codegen test for `reduction(inscan, +: a[:n], b)` with both `scan inclusive` and `scan exclusive` inside `parallel for`.

Important symbols/configuration: `baz(int n)` uses static array `a[10]` and scalar `b`; FileCheck validates temporary per-iteration buffers, input/scan phases, prefix-scan tree accumulation using `log2/ceil`, memcpy-based array-section handling, and final writeback to static storage.

Dependencies/integration: depends on OpenMP inscan lowering, runtime loop outlining, VLA buffer allocation, and scalar/array-section prefix accumulation logic.

Risks/study notes: this is algorithmically rich. It shows Clang lowers scans by materializing per-iteration snapshots and then performing a tree-style accumulation across those snapshots before resuming the scan phase.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_schedule_messages.cpp`
Purpose: diagnostics for `schedule(...)` on `parallel for`.

Important symbols/configuration: `tmain<T,S,N,ST>` and `main` check accepted schedule kinds/modifiers (`static/dynamic/guided/auto/runtime/monotonic/nonmonotonic/simd`), malformed syntax, chunk-expression typing and positivity, duplicate clause rejection, invalid identifiers, and `default(none)` interaction when chunk expressions reference outer vars.

Dependencies/integration: exercises schedule-clause parser, chunk-expression semantics, and data-sharing analysis for expressions embedded in clause arguments.

Risks/study notes: chunk expressions can trigger both schedule diagnostics and `default(none)` sharing errors; this file is useful for seeing those combined paths.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_simd_aligned_codegen.cpp`
Purpose: codegen test for `#pragma omp parallel for simd aligned(c)`.

Important symbols/configuration: `foo(float *c)` is intentionally minimal; FileCheck verifies that the outlined function emits `llvm.assume` with 16-byte alignment for `c`, then lowers the combined `parallel for simd` loop with the expected runtime calls and vector-access-group metadata.

Dependencies/integration: depends on combined-directive lowering, alignment-clause translation to IR assumptions, and loop metadata generation.

Risks/study notes: small but ABI-relevant. The key behavior is that `aligned(c)` becomes an IR alignment assumption on the loaded pointer in the outlined region.
