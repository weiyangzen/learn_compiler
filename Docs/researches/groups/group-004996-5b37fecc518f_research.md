## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/RetainCountChecker/RetainCountChecker.h`
- Purpose: declares the core retain-count checker family for Core Foundation, Objective-C, and OSObject ownership tracking in the static analyzer.
- Important symbols: `RefVal` is the key typestate payload, carrying retain count, autorelease count, static `QualType`, ownership/error `Kind`, `ObjKind`, and limited ivar-access history via bitfields. `makeOwned()`/`makeNotOwned()` create canonical starting states; arithmetic/operators encode retain/release/autorelease transitions.
- Checker surface: `RetainCountChecker` subscribes to many analyzer callbacks (`Bind`, `DeadSymbols`, `BeginFunction`, `EndFunction`, `PostStmt`, `PostCall`, `RegionChanges`, `eval::Assume`, `eval::Call`), showing this checker both models effects and emits diagnostics.
- Dependencies: tightly coupled to `RetainSummaryManager`, path-sensitive state (`ProgramStateRef`, `SymbolRef`, `CallEvent`), and diagnostics types from `RetainCountDiagnostics.h`.
- Integration role: this header defines the public contract used by the retain-count implementation and diagnostics code, including error classification (`errorKindToBugKind`), leak processing, summary application, and special tags (`DeallocSentTag`, `CastFailTag`) consumed by visitors.
- Risks/study notes: `RefVal` bitfield widths are asserted but still fragile if enums expand; `getPreferredFrontend()` documents a known reporting ambiguity when both Cocoa and OSObject frontends are enabled; `IvarAccessHistory` is deliberately lossy, so direct-ivar ownership reasoning is approximate.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/RetainCountChecker/RetainCountDiagnostics.cpp`
- Purpose: implements path-diagnostic text and visitor behavior for retain-count findings, including leaks, ownership transitions, and mismatched consumed-parameter behavior.
- Important symbols: `shouldGenerateNote()` formats refcount/autorelease/release/return transitions from `RefVal`; `generateDiagnosticsForCallLike()` explains creation sites for function, method, `new`, and ObjC message results; `RefCountReportVisitor` and `RefLeakReportVisitor` attach path notes and end-of-path summaries.
- Dependencies: uses analyzer graph primitives (`ExplodedNode`, `CallExitBegin`, `StmtPoint`), call modeling (`CallEventManager`), and checker tags from `RetainCountChecker`.
- Integration role: this file is the bridge between symbolic ownership state and human-readable bug reports. It reconstructs allocation sites, parameter origins, moved bindings, and naming-convention violations for returned ownership leaks.
- Risks: diagnostics are heavily heuristic. Allocation-site recovery walks predecessor nodes and bindings; if modeling changes, notes may degrade or misattribute storage. Some logic assumes statement-backed allocations and comments admit potential crashes for implicit-call allocations.
- Study notes: watch `GetAllocationSite()`, `findBindingToReport()`, and the treatment of `ErrorLeakReturned`; those functions encode most of the “why this path/report looks the way it does” policy.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/RetainCountChecker/RetainCountDiagnostics.h`
- Purpose: declares retain-count-specific bug types and the specialized bug report classes used by the checker.
- Important symbols: `RefCountBug` wraps `BugType` with a separate `ReportMessage`; `RefCountFrontend` owns concrete bug categories such as `UseAfterRelease`, `ReleaseNotOwned`, `LeakWithinFunction`, and `LeakAtReturn`.
- Integration role: `RefCountReport` and `RefLeakReport` specialize `PathSensitiveBugReport` so leaks can use allocation-site-based uniqueness and custom descriptions instead of the default bug message.
- Dependencies: relies on `PathDiagnostic`, `RetainSummaryManager` types, and bug reporter visitor infrastructure.
- Risks/study notes: leak reports intentionally override normal range handling and description generation; understanding `RefLeakReport` is necessary to explain why leak diagnostics often point at allocation sites rather than the function exit where the leak is discovered.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ReturnPointerRangeChecker.cpp`
- Purpose: warns when a returned pointer is provably outside the bounds of its original object, targeting end-pointer misuse that looks like a potential buffer overflow.
- Important symbols: single checker `ReturnPointerRangeChecker` on `check::PreStmt<ReturnStmt>`; uses `ElementRegion`, `getDynamicElementCount()`, and `assumeInBoundDual()` to reason about returned element offsets.
- Dependencies: depends on dynamic extent modeling and path-sensitive range assumptions from the core analyzer.
- Integration role: a focused checker that emits one `PathSensitiveBugReport` with optional notes identifying the declaring object and concrete element count/index.
- Risks: intentionally suppresses the one-past-the-end case (`Idx == ElementCount`) to avoid false positives for iterator-like returns; only handles returns that resolve to `ElementRegion`, so pointer arithmetic hidden behind other abstractions is invisible.
- Study notes: the checker is purely path-sensitive and non-modeling; it trusts existing extent information, so precision is only as good as upstream region/extent modeling.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ReturnUndefChecker.cpp`
- Purpose: detects undefined/garbage return values and null references returned from functions.
- Important symbols: `ReturnUndefChecker` hooks `PreStmt<ReturnStmt>`; `emitUndef()` reports undefined returns, `checkReference()` splits state on reference-nullness and reports guaranteed-null reference returns.
- Dependencies: uses `CallEvent::getDeclaredResultType()` to recover the declared return type and bugreporter value tracking for explanation.
- Integration role: this is a lightweight correctness checker layered on core SVal semantics rather than custom state.
- Risks: special-cases `void` returns and block returns with missing declared types, so behavior depends on how sema/AST encode the return expression. Reference checking only fires when nullness is fully constrained.
- Study notes: `emitBug()` centralizes report creation; the interesting design point is that null reference returns are modeled as a path split, not just a direct complaint.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ReturnValueChecker.cpp`
- Purpose: models a Clang/LLVM-specific convention where certain parser/error-reporting methods always return `true`, reducing false positives from generic boolean-return assumptions.
- Important symbols: `ReturnValueChecker`, `Methods` (`CallDescriptionSet`) listing known always-true methods, `checkPostCall()` forcing the return value into the true branch when possible.
- Dependencies: depends on `CallDescription` matching and note tags; no custom bug reports are emitted.
- Integration role: hidden modeling checker only. It nudges symbolic execution rather than surfacing end-user diagnostics.
- Risks: list-driven and codebase-specific; stale entries or missing methods directly affect precision. The false-return path is only annotated with a note, not treated as an error.
- Study notes: this is a good example of using the analyzer to encode project conventions rather than language/library semantics.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/RunLoopAutoreleaseLeakChecker.cpp`
- Purpose: AST-only checker for Objective-C/XPC patterns where temporary autoreleased objects are created before launching the main run loop and may live until process exit.
- Important symbols: matcher bindings like `RunLoopBind`, `RunLoopRunBind`, `OtherMsgBind`, `AutoreleasePoolBind`; `seenBefore()` approximates order within a statement tree; `checkTempObjectsInSamePool()` and `checkTempObjectsInNoPool()` build the two main matchers.
- Dependencies: uses AST matchers rather than path-sensitive execution, plus basic bug reporting through `EmitBasicReport`.
- Integration role: complementary to retain-count analysis; it catches structural autorelease-pool misuse patterns that do not need symbolic ownership tracking.
- Risks: `seenBefore()` is explicitly incomplete/unsound as an ordering approximation; matcher-based detection may miss semantically equivalent cases or flag unusual but safe code layouts.
- Study notes: distinction between “same autorelease pool” and “no pool / pool of last resort” is central to the emitted message wording.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/STLAlgorithmModeling.cpp`
- Purpose: models `std::find`-like algorithms so iterator return values carry useful symbolic position constraints.
- Important symbols: `STLAlgorithmModeling` on `eval::Call`, large `Callbacks` map for `find`, `find_if`, `lower_bound`, `search`, etc.; `Find()` conjures a return iterator and constrains its offset relative to begin/end iterator positions.
- Dependencies: depends on iterator modeling from local `Iterator.h`, `CallDescriptionMap`, and symbolic comparison via `SValBuilder::evalBinOp`.
- Integration role: precision-improving library model. It augments return iterators with container/offset relationships and optionally adds a “not found == end iterator” branch when `AggressiveStdFindModeling` is enabled.
- Risks: only activates when argument types look like iterators and only for forward-position assumptions; reverse iterators are explicitly unsupported. Aggressive mode changes path exploration shape and may affect false-positive/false-negative balance.
- Study notes: the two transitions in `Find()` are important: “found somewhere in range” is always added; “not found == end” is gated by analyzer option.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/SetgidSetuidOrderChecker.cpp`
- Purpose: detects suspicious privilege-drop ordering where `setuid(getuid())` is followed by `setgid(getgid())`, a sequence likely to fail.
- Important symbols: `LastSetPrivilegeCall` and `LastSetuidCallSVal` program-state traits; `processSetuid()`, `processSetgid()`, and `evalAssume()` which suppresses the warning on branches checking setuid failure.
- Dependencies: built on `CallDescription` matching for libc privilege APIs and symbolic branch reasoning for the setuid return value.
- Integration role: small state machine checker tracking recent privilege-revocation intent across calls.
- Risks: intentionally pattern-specific. It only recognizes direct `getuid()`/`getgid()` calls in argument 0 and resets state on other privilege-changing APIs, so wrappers or reordered expressions are out of scope.
- Study notes: note-tagging the `setuid` call and later marking its return symbol interesting is the mechanism that ties the final report back to the earlier call site.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/SimpleStreamChecker.cpp`
- Purpose: tracks `fopen`/`fclose` usage to report double-closes and leaked file streams.
- Important symbols: `StreamState` (`Opened`/`Closed`), `StreamMap` program-state map, `checkPostCall()` for `fopen`, `checkPreCall()` for `fclose`, `checkDeadSymbols()` for leak detection, and `checkPointerEscape()` to stop tracking escaped handles.
- Dependencies: uses `CallDescription`, symbol liveness, and pointer-escape callbacks from the analyzer core.
- Integration role: classic resource-state checker with minimal modeling and no interprocedural ownership protocol beyond escape pruning.
- Risks: optimistic on escapes: once a file handle escapes, it is dropped from tracking unless the call is known harmless. This reduces false positives but can miss real leaks. Leak detection also assumes null return means `fopen` failed.
- Study notes: `guaranteedNotToCloseFile()` is conservative and system-header-based; this greatly affects whether handles survive opaque calls.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/SmartPtr.h`
- Purpose: declares the inter-checker API for standard smart-pointer reasoning.
- Important symbols: `isStdSmartPtrCall`, `isStdSmartPtr` overloads, `isNullSmartPtr`, and `getNullDereferenceBugType`.
- Integration role: shared contract between the smart-pointer modeling checker and consumers such as the null-dereference checker.
- Dependencies: only exposes analyzer-level types (`CallEvent`, `ProgramStateRef`, `MemRegion`, `BugType`).
- Risks/study notes: this header is intentionally narrow; nullness is exposed, but ownership/lifetime details are not, so downstream checkers can only build on a limited abstraction.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/SmartPtrChecker.cpp`
- Purpose: emits diagnostics for dereferencing null C++ standard smart pointers.
- Important symbols: `SmartPtrChecker` on `check::PreCall`, `NullDereferenceBugType`, `checkPreCall()` filtering `operator*` and `operator->` on smart-pointer calls, `reportBug()` and `explainDereference()`.
- Dependencies: depends entirely on `SmartPtr.h` inter-checker queries; it does not maintain its own state.
- Integration role: diagnostic frontend for smart-pointer nullness. `SmartPtrModeling` supplies null/non-null state; this file turns that into user-facing reports.
- Risks: only checks member operator calls recognized as `OO_Star` or `OO_Arrow`; if modeling misses the null state or calls are not represented as expected, no bug is emitted.
- Study notes: `NullDereferenceBugTypePtr` is global so other checker code can tailor note tags to this specific bug type.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/SmartPtrModeling.cpp`
- Purpose: path-sensitive model for `std::unique_ptr`, `std::shared_ptr`, and `std::weak_ptr` behaviors relevant to nullness and value propagation.
- Important symbols: `TrackedRegionMap` maps smart-pointer regions to inner raw-pointer `SVal`s. Core handlers model constructors, move construction/assignment, `reset`, `release`, `swap`, `get`, bool conversion, comparison operators, `std::swap`, `std::make_unique*`, and ostream insertion.
- Configuration: `ModelSmartPtrDereference` controls whether null-dereference-oriented modeling is enabled; it is read from checker options at registration.
- Dependencies: coupled to move-state support from `Move.h`, analyzer region invalidation/liveness, and comparison/call description machinery.
- Integration role: foundational smart-pointer semantics provider. It preserves symbolic pointer identity across smart-pointer operations so null checks, dereference checks, and comparisons remain precise.
- Risks: modeling is selective and stateful. Unhandled methods can invalidate precision; some TODOs note missing raw-pointer handoff to `MallocChecker`, limited visitor explanations, and partial moved-from handling. `handleReset()` assumes pointer-typed arg 0, matching the visible API paths only.
- Study notes: `retrieveOrConjureInnerPtrVal()`, `handleBoolConversion()`, and `updateMovedSmartPointers()` are the core state-transition routines; `checkLiveSymbols()` is necessary so tracked inner symbols are not garbage-collected prematurely.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/StackAddrEscapeChecker.cpp`
- Purpose: detects stack-address escape bugs: returning pointers/references to stack storage, storing stack addresses into globals/caller-visible memory, and capturing stack objects in asynchronously executed blocks.
- Important symbols: checker family `StackAddrEscapeChecker` with two frontends (`StackAddrEscape`, `StackAddrAsyncEscape`); bug types `StackLeak`, `ReturnStack`, `CapturedStackAsync`; major helpers include `genName()`, `FindEscapingStackRegions()`, `checkAsyncExecutedBlockCaptures()`, and the end-function binding scan callback.
- Dependencies: uses rich region taxonomy (`VarRegion`, `AllocaRegion`, `BlockDataRegion`, `CXXTempObjectRegion`, `CXXLifetimeExtendedObjectRegion`, globals/stack spaces), store iteration, reachable-symbol scanning, and ExprEngine cleanup-node tagging.
- Integration role: combines path-sensitive return checking (`PreStmt<ReturnStmt>`), async API checking (`PreCall` for `dispatch_async`/`dispatch_after`), and post-frame store inspection (`EndFunction`) to catch multiple stack escape channels.
- Risks: large heuristic surface. It deliberately suppresses some cases such as copied blocks, returned record-by-value constructions, captured semaphores, `alloca` referrers, and opaque-call invalidated symbols to reduce false positives. Those suppressions also create blind spots.
- Study notes: this file is effectively three checkers in one. The return-path leak scan and the end-function binding scan solve different problems and should be studied separately.
