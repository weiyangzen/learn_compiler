## `sources/llvm-project/clang/test/Analysis/iterator-range.cpp`
- Purpose: exhaustive regression suite for `alpha.cplusplus.IteratorRange`, covering dereference, arithmetic, subscripting, `std::advance/next/prev`, pointer iterators, and post-mutation invalidation.
- Key configuration: two RUN lines toggle `c++-container-inlining`; analyzer runs with `core,cplusplus,alpha.cplusplus.IteratorRange`, text output, and aggressive binary simplification.
- Important symbols: `return_any_iterator()` forces unknown-state coverage; `cont_with_ptr_iterator` checks raw-pointer iterator modeling; `gh65009__no_crash_on_ranges_next()` is a no-crash guard for `std::ranges::next`.
- Dependencies: simulated C++ headers, `std::vector`, standard iterator helpers, and expected-warning / expected-note annotations used by `-verify`.
- Integration role: validates analyzer state transitions around begin/end boundaries and ensures diagnostics survive container mutation notes such as `pop_back()`.
- Risks/study notes: several `FIXME` markers document known imprecision, especially `operator[]` modeling with signed offsets and distinguishing dereference-vs-movement failures.

## `sources/llvm-project/clang/test/Analysis/kmalloc-linux.c`
- Purpose: checks `unix.Malloc` modeling of Linux `kmalloc` and FreeBSD-style 3-arg `malloc`, especially zero-initialization flags and leak/free behavior.
- Key configuration: Linux triple, `core` plus `unix.Malloc`, and `-Wno-incompatible-library-redeclaration` to allow kernel-like prototypes.
- Important symbols: `__GFP_ZERO`, `ZERO_SIZE_PTR`, `kmalloc`, `kfree`, and 3-arg `malloc(size, mtp, flags)`.
- Dependencies: analyzer must understand flag-sensitive initialization and special-case freeing `ZERO_SIZE_PTR`.
- Integration role: bridges malloc-checker behavior to non-libc allocators and validates that kernel constants do not trigger false positives.
- Risks/study notes: indeterminate flags are intentionally treated conservatively as potentially uninitialized; constant free checking distinguishes sanctioned sentinel `16` from arbitrary constants.

## `sources/llvm-project/clang/test/Analysis/lambda-capture-structured-binding.cpp`
- Purpose: verifies lambda capture semantics when the captured name originates from structured bindings of arrays, tuple-like objects, and data members.
- Key configuration: C++20, `core` plus `debug.ExprInspection`, `inline-lambdas=true`.
- Important symbols: `clang_analyzer_warnIfReached`, `clang_analyzer_eval`, structured bindings via `auto& [i]` and `auto [i]`, and simple `struct S`.
- Dependencies: simulated C++ headers for `std::pair` and structured binding support.
- Integration role: checks that by-value and by-reference captures of bound names preserve analyzer-visible mutation semantics across inline lambda calls.
- Risks/study notes: every case expects final `i == 6`, so this file is mainly about binding identity propagation rather than diagnostics.

## `sources/llvm-project/clang/test/Analysis/lambda-convert-to-func-ptr.cpp`
- Purpose: confirms analyzer support for non-capturing lambdas converting to function pointers.
- Key configuration: C++11, `core,debug.ExprInspection`, `inline-lambdas=true`.
- Important symbols: direct conversion `int (*)() = []{...};`, parameterized conversion, and `callBack(int (*)(int), int)`.
- Dependencies: no headers; relies on language-level lambda-to-function-pointer conversion.
- Integration role: ensures the analyzer can evaluate calls through converted lambdas and through function-parameter callbacks.
- Risks/study notes: intentionally minimal; failure here usually indicates broken call modeling or lambda inlining, not dataflow complexity.

## `sources/llvm-project/clang/test/Analysis/lambda-notes.cpp`
- Purpose: regression test for diagnostic path/note emission when the bug originates inside an inlined lambda.
- Key configuration: C++11, `core.DivideZero`, `inline-lambdas=true`, plist output compared against a checked-in normalized reference.
- Important symbols: `diagnosticFromLambda()` and the division `5/i` inside `[=]{...}();`.
- Dependencies: `tail`, `%normalize_plist`, and `diff` in the RUN lines; expected plist fixture under `Inputs/expected-plists`.
- Integration role: validates that bug reports emitted from lambda bodies preserve stable plist structure.
- Risks/study notes: this is output-format sensitive; failures may come from note ordering or plist normalization, not just analysis logic.

## `sources/llvm-project/clang/test/Analysis/lambdas-generalized-capture.cpp`
- Purpose: covers generalized lambda capture (`[x=...]`) semantics, including side effects, helper-call initialization, and path splitting.
- Key configuration: C++14, `core,deadcode,debug.ExprInspection`.
- Important symbols: `generalizedCapture`, `sideEffectsInGeneralizedCapture`, `addOne`, and `caseSplitInGeneralizedCapture`.
- Dependencies: no headers; uses `clang_analyzer_eval` heavily.
- Integration role: checks that capture initializers evaluate once, preserve stored values across repeated calls, and participate in symbolic branching.
- Risks/study notes: `caseSplitInGeneralizedCapture` intentionally expects both TRUE and FALSE, documenting analyzer path sensitivity on capture initialization.

## `sources/llvm-project/clang/test/Analysis/lambdas-modern.cpp`
- Purpose: tests modern lambda capture forms with prvalue initialization and move-only types.
- Key configuration: C++14 and C++17 runs, `core,debug.ExprInspection`, `inline-lambdas=true`.
- Important symbols: `Elided`, `testCopyElidedObjectCaptured`, `MakeUniquePtr`, and `testCopyElidedUniquePtr`.
- Dependencies: simulated C++ headers for `std::make_unique` and `std::vector`.
- Integration role: validates capture copy-elision/materialization behavior and that move-only captures do not block control-flow progress.
- Risks/study notes: `clang_analyzer_warnIfReached()` after a lambda using a unique_ptr capture asserts the analyzer does not lose the path due to ownership modeling.

## `sources/llvm-project/clang/test/Analysis/lambdas.cpp`
- Purpose: broad lambda semantics suite covering capture modes, deferred invocation, nested lambdas, `this`, function pointers, VLAs, templates, dead-store interaction, and CFG dumping.
- Key configuration: two analysis modes toggle `inline-lambdas`; third RUN dumps CFG for FileCheck. The `NO_INLINING` branch expects no diagnostics.
- Important symbols: `basicCapture`, `deferredLambdaCall`, `multipleCaptures`, `testAliasingBetweenParameterAndCapture`, `RandomClass`, `DontCrash`, dead-store tests, and `invalidate_static_on_unknown_lambda`.
- Dependencies: simulated C++ headers; `debug.DumpCFG`; FileCheck patterns at file end.
- Integration role: central regression coverage for lambda capture materialization and side effects across analyzer subsystems: inlining, dead stores, reachability, and CFG generation.
- Risks/study notes: the file deliberately distinguishes copied references vs referenced references, mutable lambda state persistence across repeated calls, and conservative behavior when inlining is disabled.

## `sources/llvm-project/clang/test/Analysis/lifetime-cfg-output.cpp`
- Purpose: verifies CFG lifetime markers (`Implicit destructor`, `Lifetime ends`) across scopes, references, arrays, branches, loops, gotos, and jumps.
- Key configuration: `debug.DumpCFG` with `cfg-lifetime=true`, exceptions enabled, checked via FileCheck.
- Important symbols: class `A` with non-trivial destructor and conversion operator, `extern bool UV`, plus many `test_*` functions exercising scoping constructs.
- Dependencies: FileCheck output embedded as comments; analyzer CFG must model destructor sequencing precisely.
- Integration role: defines expected CFG shape for lifetime-aware analysis, especially destruction order and block boundaries around control-flow edges.
- Risks/study notes: file itself notes limited coverage for trivially destructible types; many cases are sensitive to exact ordering of lifetime-end nodes.

## `sources/llvm-project/clang/test/Analysis/lifetime-extended-regions.cpp`
- Purpose: exercises region modeling for lifetime extension of temporaries bound to references, including members, arrays, ternaries, aggregates, lambdas, structured bindings, and propagation through helper calls.
- Key configuration: multiple C++14/C++17 runs, `core,alpha.core,debug.ExprInspection`, optional constructor elision toggle, `-Wno-dangling`.
- Important symbols: `clang_analyzer_dump`, `create<T>()`, `select`, `Composite`, `Derived`, `Array<T>`, `RefAggregate`.
- Dependencies: analyzer region printer output matched with regexes in expected diagnostics.
- Integration role: validates that extended temporaries are represented as dedicated regions and distinguishes true lifetime extension from dangling temporary references.
- Risks/study notes: several comments mark known gaps, notably aggregate default-member-initializer extension and compiler-version divergence for reference captures in lambdas.

## `sources/llvm-project/clang/test/Analysis/lifetime-extension.cpp`
- Purpose: regression suite for lifetime extension, temporary destruction, destructor dispatch, move/copy elision, and address preservation.
- Key configuration: many RUN combinations toggle `cfg-temporary-dtors`, `c++-temp-dtor-inlining`, C++11 vs C++17, and `MOVES`.
- Important symbols: namespaces `pr17001_call_wrong_destructor`, `pr19539_crash_on_destroying_an_integer`, `maintain_original_object_address_on_lifetime_extension`, `maintain_original_object_address_on_move`, and `maintain_address_of_copies`.
- Dependencies: `clang_analyzer_eval` and `clang_analyzer_checkInlined`.
- Integration role: checks both semantic correctness and no-crash behavior when temporaries are extended, moved, or elided.
- Risks/study notes: multiple `FIXME` comments document unsupported binary-conditional lifetime extension and aggregate cases; C++17 RUN lines are explicitly no-crash only.

## `sources/llvm-project/clang/test/Analysis/lit.local.cfg`
- Purpose: local lit configuration for the `clang/test/Analysis` directory.
- Important configuration: switches tests to `ShTest(execute_external)`, defines `%normalize_plist` to strip unstable plist lines, and marks the suite unsupported when `clang_staticanalyzer` is absent.
- Dependencies: `lit.formats` and outer `config.root`.
- Integration role: stabilizes output-based analyzer tests, especially plist diffs.
- Risks/study notes: normalization removes version and absolute-path noise; SARIF normalization is delegated elsewhere, so plist and SARIF paths are intentionally split.

## `sources/llvm-project/clang/test/Analysis/live-bindings-test.cpp`
- Purpose: tests dead-store/liveness handling for structured bindings, including globals, references, pointer reads, and user-defined tuple-like decomposition.
- Key configuration: C++17, `core,deadcode`.
- Important symbols: `GetNumbers`, `used_binding`, `unused_binding_*`, globals `globalA`..`globalD`, and custom tuple protocol for `Mytuple`.
- Dependencies: minimal local `std` tuple machinery declarations to enable structured binding decomposition without full headers.
- Integration role: checks that the analyzer treats the decomposed binding as a single initialized value for dead-store warnings while still tracking per-name uses.
- Risks/study notes: copy from parameter `S s` is intentionally not warned because copy constructors may have side effects.

## `sources/llvm-project/clang/test/Analysis/live-stmts.cpp`
- Purpose: validates `debug.DumpLiveExprs` output and liveness propagation across CFG blocks, branches, loops, lambdas, and logical/ternary expressions.
- Key configuration: dump piped to FileCheck.
- Important symbols: `testThatDumperWorks`, loop-body expression tests, `test_lambda_refcapture`, and `logicalOpInTernary`.
- Dependencies: FileCheck comments define expected live expressions per block.
- Integration role: guards CFG liveness implementation against over-propagating expressions across blocks and against mishandling short-circuit operators.
- Risks/study notes: several tests are pure “empty live set” regressions; failure often means stale expressions are leaking between CFG blocks.

## `sources/llvm-project/clang/test/Analysis/live-variables.cpp`
- Purpose: targeted regression for live-variable computation in the presence of short-circuit operators wrapped by `ExprWithCleanups`.
- Key configuration: `core`, expected no diagnostics.
- Important symbols: class `B` with destructor, `foo()`, and `test()` with `p != 0 && getBool() && foo().m && getBool()`.
- Dependencies: non-trivial destructor forces cleanup-wrapped expression shape.
- Integration role: ensures liveness stays correct enough that dereference `*p` is not falsely flagged inside the guarded branch.
- Risks/study notes: comment ties the case to PR18159 and CFG special-casing for short-circuit logic.

## `sources/llvm-project/clang/test/Analysis/llvm-conventions.cpp`
- Purpose: tests `alpha.llvm.Conventions` checker on LLVM/Clang-specific API and AST conventions.
- Key configuration: C++14, `core,alpha.llvm.Conventions`.
- Important symbols: large forward-declared `llvm::StringRef` API surface; Clang AST-like structs `Type` and `Decl`; tests around binding temporary `std::string` to `StringRef`.
- Dependencies: simulated C++ headers plus local forward declarations of LLVM/Clang types.
- Integration role: ensures the checker warns about heap-allocating fields inside AST node classes and documents planned `StringRef` lifetime checks with `TODO` comments.
- Risks/study notes: temporary-to-`StringRef` cases currently do not warn, so this file mixes active assertions and known missing diagnostics.

## `sources/llvm-project/clang/test/Analysis/loc-folding.cpp`
- Purpose: checks symbolic location folding and ordering for pointer arithmetic on array elements and unknown bases.
- Key configuration: `core,debug.ExprInspection`, `eagerly-assume=false`.
- Important symbols: `element_*` and `base_*` functions using `clang_analyzer_eval(arr + off > arr)`.
- Dependencies: no headers; purely symbolic pointer comparisons.
- Integration role: validates that constant and constrained offsets fold to TRUE while truly unknown offsets remain UNKNOWN.
- Risks/study notes: `element_complex` uses `clang_analyzer_eval(arr + comp)` rather than a comparison, implicitly relying on non-null/truthiness of computed locations.

## `sources/llvm-project/clang/test/Analysis/logical-ops.c`
- Purpose: regression coverage for logical `&&` / `||` reasoning, pointer truthiness, mixed integer/boolean expressions, and historical analyzer crashes.
- Key configuration: `core,debug.ExprInspection`, `eagerly-assume=false`.
- Important symbols: `testAnd`, `testOr`, `between`, `undef/useUndef`, `ambiguous_backtrack_1/2`.
- Dependencies: none beyond builtin semantics.
- Integration role: ensures logical operators yield expected integer results, avoid crashes on undefined-return and function-pointer expressions, and preserve path reasoning through ambiguous backtracking.
- Risks/study notes: several functions are explicitly “These crashed the analyzer at some point”; stability is as important as precision here.

## `sources/llvm-project/clang/test/Analysis/loop-assumptions.c`
- Purpose: exercises `ExprEngine::processBranch` heuristics for opaque loop conditions, especially “don’t assume third iteration” and `assume-at-least-one-iteration`.
- Key configuration: four RUN combinations vary `eagerly-assume` and `assume-at-least-one-iteration`; warning tags distinguish expected behaviors.
- Important symbols: `clang_analyzer_numTimesReached`, `clang_analyzer_dump`, and representative cases like `opaqueCondition`, `dontAssumeFourthIterartion`, `shortCircuitInLoopCondition`, and `innerLoopOpaqueCondition`.
- Dependencies: none beyond analyzer inspection hooks.
- Integration role: documents intended branch-pruning policy for loops with unknown bounds and interaction with short-circuiting and nested loops.
- Risks/study notes: comments explicitly call out current corner cases and low-priority inconsistencies, especially subexpression eager-assume behavior.

## `sources/llvm-project/clang/test/Analysis/loop-based-inlining-prevention.c`
- Purpose: tests legacy heuristics that blacklist functions from inlining after loop-heavy analysis reaches the max-loop limit.
- Key configuration: default mode vs `inline-functions-with-ambiguous-loops=true`.
- Important symbols: `inner_fixed_loop_*`, `inner_parametrized_loop_*`, `inner_conditional_loop`, `inner_ambiguous_loop`, and paired outer callers.
- Dependencies: `clang_analyzer_dump` and unknown-returning `getNum()`.
- Integration role: captures how loop behavior in callees affects later call-site precision and cross-entry-point memoization.
- Risks/study notes: many `FIXME-BUT-NEEDED` comments acknowledge behavior is intentionally imprecise but performance-relevant; this file is about tradeoffs, not ideal semantics.

## `sources/llvm-project/clang/test/Analysis/loop-block-counts.c`
- Purpose: regression test for block-count-based loop handling when stack addresses are stored into array elements across iterations.
- Key configuration: `core,debug.ExprInspection`.
- Important symbols: `callee(void **p)`, `loop`, and `loopWithCall`.
- Dependencies: analyzer stack-address escape warning machinery.
- Integration role: shows that repeated loop iterations may conflate per-iteration locals, yielding overly strong equality results after the loop.
- Risks/study notes: both post-loop equality checks are tagged `FIXME`; current outcomes (`FALSE`/`TRUE`) are known precision bugs.

## `sources/llvm-project/clang/test/Analysis/loop-unrolling.cpp`
- Purpose: comprehensive test suite for loop unrolling, unroll cutoffs, non-unrollable patterns, nested loops, recursion, and step-budget limits.
- Key configuration: `unroll-loops=true`, `cfg-loopexit=true`, C++17, two exploration strategies (`unexplored_first_queue` and `dfs`).
- Important symbols: `clang_analyzer_numTimesReached`, `getNum`, `foo`, many `simple_*`, `nested_*`, `recursion_unroll*`, and step-limit tests.
- Dependencies: analyzer exploration strategy and loop-exit CFG support materially affect expectations.
- Integration role: defines which loop-counter patterns are considered analyzable enough to fully unroll versus widened/limited to default loop counts.
- Risks/study notes: capturing loop counters by value vs reference is explicitly tested; some expected counts differ by strategy, so failures may be scheduler-related rather than semantic.

## `sources/llvm-project/clang/test/Analysis/loop-widening-ignore-static-methods.cpp`
- Purpose: no-diagnostic assertion regression ensuring loop widening ignores static methods.
- Key configuration: `widen-loops=true`, `-analyzer-max-loop 2`, `REQUIRES: asserts`.
- Important symbols: `Test::foo()` containing `for(;;){}`.
- Dependencies: assertion-enabled builds only.
- Integration role: protects widening code from walking/static-method assumptions that previously triggered assertions.
- Risks/study notes: this is a pure no-crash/no-assert guard.

## `sources/llvm-project/clang/test/Analysis/loop-widening-notes.cpp`
- Purpose: validates textual notes emitted by loop widening for `for`, `while`, `do-while`, and range-for loops.
- Key configuration: `core,alpha.core`, `widen-loops=true`, `-analyzer-max-loop 2`, text output, `eagerly-assume=false`.
- Important symbols: `test_for_bug_25609`, `while_analyzer_output`, `do_while_analyzer_output`, `test_for_loop`, `test_for_range_loop`.
- Dependencies: bug reports with note sequencing are checked through `expected-note`.
- Integration role: ensures widened-loop diagnostics still explain loop entry/exit and value assignment history.
- Risks/study notes: emphasis is on note quality and no-crash behavior; several cases intentionally culminate in null dereference or division-by-zero after widened loops.

## `sources/llvm-project/clang/test/Analysis/loop-widening-preserve-reference-type.cpp`
- Purpose: regression test that loop widening preserves reference-region typing for bound temporaries/base-subobject references.
- Key configuration: `core,unix.Malloc,debug.ExprInspection`, `widen-loops=true`.
- Important symbols: `struct A`, `struct B : A`, alias `using AR = const A &`, and two `invalid_type_*` functions.
- Dependencies: destructor on `A` ensures non-trivial object behavior.
- Integration role: checks that post-widening the analyzer still knows a reference cannot be null and preserves base/reference identity.
- Risks/study notes: expected warnings combine `TRUE` with the generic “reference cannot be bound to dereferenced null pointer” assumption note.

## `sources/llvm-project/clang/test/Analysis/loop-widening.c`
- Purpose: core loop-widening behavior suite covering preserved state, exits, infinite loops, post-loop unknowns, nested loops, and a null-terminator crash regression.
- Key configuration: `widen-loops=true`, `-analyzer-max-loop 4`; second RUN adds iterator checker and `TEST_NULL_TERM`.
- Important symbols: `clang_analyzer_eval`, `clang_analyzer_warnIfReached`, globals `a_global`/`g_global`, and many loop variants.
- Dependencies: `malloc/free` modeling participates in leak checks after widened loops.
- Integration role: validates state invalidation and widening effects on path reachability and value precision.
- Risks/study notes: multiple comments call out deliberate loss of precision once widening occurs; some loops are expected to remain reachable while infinite variants must suppress reachability.

## `sources/llvm-project/clang/test/Analysis/loop-widening.cpp`
- Purpose: C++ no-crash regression for bug report construction through widened infinite loops with null object pointers.
- Key configuration: `core`, `widen-loops=true`, `track-conditions=false`, `-analyzer-max-loop 2`, text output.
- Important symbols: namespace `pr43102`, class `A`, globals `g`, locals `a` and `b`, and `b->m_fn1()`.
- Dependencies: note emission inside repeated loop iterations.
- Integration role: ensures widening plus C++ member-call diagnostics do not crash during path reconstruction.
- Risks/study notes: expected notes show repeated loop-entry and assignment narration before the null-call warning.

## `sources/llvm-project/clang/test/Analysis/loopexit-cfg-output.cpp`
- Purpose: verifies CFG `LoopExit` markers emitted when `cfg-loopexit=true` for different loop forms, nesting, and breaks.
- Key configuration: `debug.DumpCFG`, checked via FileCheck.
- Important symbols: `check_forloop*`, `check_while*`, `check_dowhile*`, `nested_loops*`, and `check_break`.
- Dependencies: exact CFG block numbering/content as embedded comments.
- Integration role: defines structural CFG expectations consumed by loop-aware analyses and unrolling/widening logic.
- Risks/study notes: failures here likely indicate CFG construction drift rather than checker-specific bugs.

## `sources/llvm-project/clang/test/Analysis/lvalue.cpp`
- Purpose: tiny regression that `x += y` yields a usable lvalue/location binding.
- Key configuration: `core`, expected no diagnostics.
- Important symbols: `f1()` returning `x += y`.
- Dependencies: none.
- Integration role: protects expression binding code from crashes on compound assignment result locations.
- Risks/study notes: correctness criterion is stability, not rich diagnostics.

## `sources/llvm-project/clang/test/Analysis/lvalue_elements.c`
- Purpose: checks region-printing for element lvalues in arrays and matrices with constant and symbolic indices.
- Key configuration: C11, `debug.ExprInspection`.
- Important symbols: `clang_analyzer_dump`, globals `array`, `matrix`, `const_index`, `unknown_index`.
- Dependencies: expected dump strings match internal `Element{...}` region notation.
- Integration role: validates nested `ElementRegion` construction for multi-dimensional arrays.
- Risks/study notes: useful as a low-level study file for understanding how the analyzer names subregions.

## `sources/llvm-project/clang/test/Analysis/main.c`
- Purpose: contrasts trusted global initializers in C `main()` with conservative treatment in other functions.
- Key configuration: `core,debug.ExprInspection`.
- Important symbols: globals `x`, `s`, `arr`, and functions `main` and `foo`.
- Dependencies: none.
- Integration role: encodes entry-point-specific assumptions for C programs: initial globals are valid at `main` entry but may be overwritten elsewhere.
- Risks/study notes: dual TRUE/FALSE expectations in `foo` are intentional and reflect conservative unknown external mutation.

## `sources/llvm-project/clang/test/Analysis/main.cpp`
- Purpose: C++ counterpart to `main.c`, but explicitly does not trust global initializers even inside `main`.
- Key configuration: `core,debug.ExprInspection`.
- Important symbols: same globals as the C test.
- Dependencies: C++ global initialization rules are treated conservatively by the analyzer here.
- Integration role: documents divergence between C and C++ entry modeling.
- Risks/study notes: every query in `main()` expects both TRUE and FALSE; that difference is the whole point of the file.

## `sources/llvm-project/clang/test/Analysis/malloc-annotations.c`
- Purpose: exercises ownership attributes (`ownership_returns/takes/holds`) and their interaction with `unix.Malloc`, leak/use-after-free detection, and attribute combinations.
- Key configuration: optimistic dynamic memory modeling, plus `core`, `unix.Malloc`, unreachable-code, and expr-inspection checkers.
- Important symbols: `my_malloc`, `my_free`, `my_hold`, `my_hold2`, user-defined ownership pools, GH183344 regression APIs, and many `af*` / `testGH183344_*` cases.
- Dependencies: Clang ownership attributes drive the checker instead of hardcoded API names.
- Integration role: validates custom API contracts, non-owned transitions, multiple-argument consumption, and no-crash handling for mixed return/take annotations.
- Risks/study notes: this file mixes active semantics with crash regressions; several cases intentionally model “held” memory as no longer owned by the caller.

## `sources/llvm-project/clang/test/Analysis/malloc-annotations.cpp`
- Purpose: C++ method-form counterpart to C ownership-attribute tests.
- Key configuration: `core`, unreachable-code, `unix.Malloc`, optimistic modeling.
- Important symbols: `MemoryAllocator::my_malloc/my_free/my_hold` and `af*` test functions.
- Dependencies: member-function attributes use argument index `2` because of the implicit `this`.
- Integration role: ensures ownership annotations work through C++ instance methods and pointer-to-field escapes.
- Risks/study notes: behavior mirrors the C file but specifically guards argument-index handling on methods.

## `sources/llvm-project/clang/test/Analysis/malloc-bodyfarms.c`
- Purpose: regression tests that body-farmed/system-modeled block APIs do not accidentally perturb malloc state.
- Key configuration: blocks enabled, `core,unix`.
- Important symbols: `dispatch_sync`, `dispatch_block_t`, and two leak tests around `calloc`.
- Dependencies: body farm model for `dispatch_sync`.
- Integration role: proves analyzer can inline/model the callback-capable API without losing track of heap ownership.
- Risks/study notes: both tests are no-crash first, leak-detection second.

## `sources/llvm-project/clang/test/Analysis/malloc-bodyfarms.cpp`
- Purpose: C++ analog of body-farm stability testing using `std::call_once`.
- Key configuration: `core,unix`.
- Important symbols: local `std::once_flag`, `call_once`, `callee`, and leak tests.
- Dependencies: body-farm or special modeling for `std::call_once`.
- Integration role: ensures modeled concurrency helper calls do not free or invalidate tracked heap memory spuriously.
- Risks/study notes: like the C version, correctness is that heap state survives the modeled library call unchanged.

## `sources/llvm-project/clang/test/Analysis/malloc-checker-arg-uaf.c`
- Purpose: focused checker test for reporting use-after-free when freed pointers or derived field addresses are passed as arguments to unknown functions.
- Key configuration: `core,unix.Malloc`.
- Important symbols: `use(void *)`, `struct Obj`, `test_direct_param_uaf`, `test_struct_field_uaf`, `test_nested_field`.
- Dependencies: malloc/free declarations from the simulator header.
- Integration role: validates argument checking, not just direct dereferences, and avoids false positives on constants or stack addresses.
- Risks/study notes: distinguishes safe nested alloc use before free from unsafe reuse after free.

## `sources/llvm-project/clang/test/Analysis/malloc-custom.c`
- Purpose: ensures custom/odd redeclarations of allocation APIs do not crash the analyzer.
- Key configuration: `core,unix.Malloc`, warnings suppressed for incompatible redeclarations.
- Important symbols: argumentless fake declarations of `malloc`, `realloc`, `kmalloc`, `free`, `kfree`, etc.
- Dependencies: none beyond parser tolerance.
- Integration role: robustness guard for build systems or generated code that redeclare libc names with incompatible signatures.
- Risks/study notes: explicit `expected-no-diagnostics`; any warning here is likely overmatching by API name.

## `sources/llvm-project/clang/test/Analysis/malloc-fnptr-plist.c`
- Purpose: plist-format regression for freeing a function pointer.
- Key configuration: `core,unix.Malloc`, plist output plus FileCheck on category.
- Important symbols: `fnptr`, `free((void *)fnptr)`.
- Dependencies: bug category in plist must remain `Memory error`.
- Integration role: checks both semantic diagnostics and report metadata serialization.
- Risks/study notes: this is a compact output-format regression, not a broad malloc test.

## `sources/llvm-project/clang/test/Analysis/malloc-free-after-return.cpp`
- Purpose: verifies `cplusplus.NewDelete` catches returning a pointer to storage freed by a temporary or local destructor.
- Key configuration: `cplusplus.NewDelete`.
- Important symbols: `struct S` owning `Data`, `getData()`, `freeAfterReturnTemp`, `freeAfterReturnLocal`.
- Dependencies: simulated C++ headers only.
- Integration role: exercises lifetime/destructor ordering when returning raw pointers extracted from RAII objects.
- Risks/study notes: both cases are use-after-release-at-return, not later dereference; the checker must diagnose escaping dead ownership.

## `sources/llvm-project/clang/test/Analysis/malloc-interprocedural.c`
- Purpose: interprocedural malloc-checker regression suite for wrapper alloc/free functions, leak tracking, noreturn paths, and post-call state cleanup.
- Key configuration: `unix.Malloc` with inline stack depth 5.
- Important symbols: `my_malloc1`, `my_malloc2`, `my_free1`, `reshape`, `fooWithEmptyReturn`, and multiple `test*` cases.
- Dependencies: simulator header for standard prototypes plus `exit`/`memcpy`/`strlen`.
- Integration role: confirms ownership flows through simple wrappers and that call-exit cleanup does not mask UAF or leaks.
- Risks/study notes: includes a deliberate TODO (`test5`) and regression around dead-binding removal before each call.

## `sources/llvm-project/clang/test/Analysis/malloc-plist.c`
- Purpose: plist-output regression suite for leak/UAF diagnostics, stack hints, wrapper calls, realloc failures, and visibility of variable names in reports.
- Key configuration: blocks enabled, `core,unix.Malloc`, plist output normalized via `%normalize_plist`.
- Important symbols: `diagnosticTest`, `wrapper`, `my_malloc_and_free`, `my_realloc`, `malloc_wrapper_ret`, `myfree_takingblock`, and many `function_with_leak*` helpers.
- Dependencies: normalized plist diff against expected fixture.
- Integration role: stabilizes rich bug-report serialization for many memory-checker scenarios, especially call-stack hints.
- Risks/study notes: output is intentionally sensitive to symbol naming and path explanation; many cases exist solely to pin down report wording.

## `sources/llvm-project/clang/test/Analysis/malloc-protoype.c`
- Purpose: no-crash test for strange prototypes of `malloc`/`valloc`.
- Key configuration: `core,unix.Malloc`, `expected-no-diagnostics`.
- Important symbols: redeclarations `void malloc(int)` and `void valloc(int)`.
- Dependencies: none.
- Integration role: guards API-name matching against malformed prototypes.
- Risks/study notes: filename typo (`protoype`) is in the manifest; content is intentionally tiny.

## `sources/llvm-project/clang/test/Analysis/malloc-refcounted.c`
- Purpose: tests interaction between refcount-style atomic decrement patterns and use-after-free detection.
- Key configuration: `core,unix.Malloc`.
- Important symbols: `SomeData`, `alloc_data`, `put_data`, `dec_refcounter`, `put_data_nested`, `put_data_uncond`, `put_data_unrelated_atomic`.
- Dependencies: C11 atomics (`__c11_atomic_store/fetch_sub`).
- Integration role: ensures the checker recognizes conditional frees based on refcount transitions and still diagnoses unconditional frees.
- Risks/study notes: `test_no_uaf_atomic_after` actually expects a UAF despite the name prefix; the key distinction is that the free already happened before the atomic op.

## `sources/llvm-project/clang/test/Analysis/malloc-sizeof.c`
- Purpose: validates `unix.MallocSizeof` warnings when allocated size expressions are incompatible with the pointee type.
- Key configuration: `unix.MallocSizeof`, `-Wno-alloc-size`.
- Important symbols: mismatched `malloc/calloc/realloc` casts for `long`, `struct A`, `struct B`, pointer constness, and array-size cases.
- Dependencies: standard `stddef.h`.
- Integration role: pins the checker’s type-compatibility rules, including accepted cases such as `sizeof(void*)` for `void**`.
- Risks/study notes: array cases show the checker compares full operand type, not just byte count; const-only differences are intentionally ignored.

## `sources/llvm-project/clang/test/Analysis/malloc-sizeof.cpp`
- Purpose: C++ coverage for `unix.MallocSizeof`, especially with `static_cast`.
- Key configuration: `unix.MallocSizeof`.
- Important symbols: `foo()` mismatching `malloc(sizeof(int))` to `A*`, and `bar()` contrasting `A*` vs `A**` with `sizeof(void*)`.
- Dependencies: `stddef.h`.
- Integration role: ensures C++ casts and pointer-depth compatibility use the same checker logic as C.
- Risks/study notes: concise but useful for confirming `sizeof(void*)` is treated as compatible only for pointer-to-pointer destinations.

## `sources/llvm-project/clang/test/Analysis/malloc-static-storage.cpp`
- Purpose: explores leak detection when heap pointers are stored in static locals and escape or get overwritten later.
- Key configuration: `core,unix.Malloc`.
- Important symbols: `conditional_malloc`, `malloc_twice`, `malloc_escape`, `malloc_escape_reversed`, `malloc_return_static`, `malloc_unreachable`, `malloc_cond`.
- Dependencies: helper hooks `escape`, `next_statement`, `free_whatever_escaped`.
- Integration role: tests delayed leak reporting tied to static-storage updates rather than ordinary scope exits.
- Risks/study notes: several `FIXME` comments mark known false positives/negatives once static pointers escape or are reused across calls.

## `sources/llvm-project/clang/test/Analysis/malloc-std-namespace.cpp`
- Purpose: verifies `unix.Malloc` recognizes `std::malloc` / `std::free` declarations from C++ headers.
- Key configuration: `core,unix.Malloc`, text output.
- Important symbols: `leak`, `no_leak`, `invalid_free`.
- Dependencies: simulated C++ system header with `std::malloc` and `std::free`.
- Integration role: confirms namespace-qualified libc APIs are modeled identically to global ones.
- Risks/study notes: `invalid_free` also checks path notes for freeing a local address through `std::free`.

## `sources/llvm-project/clang/test/Analysis/malloc-three-arg.c`
- Purpose: FreeBSD triple-specific regression for 3-argument `malloc` with zeroing flag semantics.
- Key configuration: `x86_64-unknown-freebsd`.
- Important symbols: `M_ZERO`, `malloc(size, NULL, flags)`, `struct test`, `foo`.
- Dependencies: simulator header for base declarations.
- Integration role: parallels `kmalloc-linux.c` but for FreeBSD ABI/prototype conventions.
- Risks/study notes: expected warning text here says `undefined` rather than `uninitialized`, so it also locks diagnostic wording.

## `sources/llvm-project/clang/test/Analysis/malloc.c`
- Purpose: the primary broad-spectrum malloc-checker test file covering tainted sizes, leaks, double frees, realloc/reallocf semantics, zero-size allocations, escapes, system-call exceptions, pointer offsets, function pointers, globals/statics, and numerous historical regressions.
- Key configuration: `core`, `unix`, expr-inspection, taint propagation/allocation, unreachable-code; warnings suppressed for some language quirks.
- Important symbols: standard allocators plus `strdup` family, escape helpers, many structs, system-header shims, and a very large set of focused `test*`/`radar*`/`PR*` cases.
- Dependencies: simulator header provides libc/system APIs that influence escape and ownership modeling.
- Integration role: serves as the central behavioral contract for `unix.Malloc` and related taint checkers across C code.
- Risks/study notes: contains many documented false negatives and `FIXME`s, so it is valuable both as regression coverage and as a map of current checker limitations.
