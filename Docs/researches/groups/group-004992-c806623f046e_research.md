## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ErrnoModeling.cpp`
- Purpose and role: implements the `ErrnoModeling` checker, which makes `errno` visible in path-sensitive analysis by storing its modeled location and state in program state; other checkers consume this via the `errno_modeling` namespace helpers.
- Important symbols and dependencies: hardcoded `ErrnoVarName` and `ErrnoLocationCalls`; checker hooks `checkASTDecl`, `checkBeginFunction`, `checkLiveSymbols`, `evalCall`; program-state traits `ErrnoRegion` and `ErrnoState`; relies on `CallDescriptionSet`, `MemRegionManager`, `SValBuilder`, and `CheckerContext`.
- Risks and study notes: portability is heuristic-driven (`errno` variable name and known accessor functions are hardcoded); top-frame initialization always creates/initializes an errno region even if unused; symbolic-region creation uses the checker field address as the symbol tag; `setErrnoForStdFailure` constrains errno to nonzero and can return null on infeasible paths.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ErrnoModeling.h`
- Purpose and role: declares the inter-checker API for reading, writing, and annotating modeled `errno` state.
- Important symbols and dependencies: `ErrnoCheckState` (`Irrelevant`, `MustBeChecked`, `MustNotBeChecked`), getters/setters for errno value/location/state, `isErrnoLocationCall`, note-tag creation, and common helpers for standard-library success/failure patterns.
- Risks and study notes: API explicitly allows “errno unavailable” via `std::optional`; callers must handle `Irrelevant` both as a real state and as the “not found” fallback; the concrete-value setter takes `uint64_t` despite the comment saying “signed integer”.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ErrnoTesterChecker.cpp`
- Purpose and role: synthetic testing checker for the `errno_modeling` API; it models fake functions that set/get errno and exercise the state transitions expected by tests.
- Important symbols and dependencies: `ErrnoTesterChecker` with `CallDescriptionMap<EvalFn>` dispatch; `evalSetErrno`, `evalGetErrno`, `evalSetErrnoIfError`, `evalSetErrnoIfErrorRange`, and `evalSetErrnoCheckState`; depends directly on `ErrnoModeling.h`.
- Risks and study notes: heavily assertion-based and test-oriented, not defensive; failure branches use fixed or symbolic errno values to drive specific analyzer paths; useful as an executable map of intended `errno` semantics for other checker authors.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ExprInspectionChecker.cpp`
- Purpose and role: debug/regression-test checker that exposes many `clang_analyzer_*` pseudo-APIs for inspecting symbolic values, reachability, taint, dead symbols, and analysis state.
- Important symbols and dependencies: `evalCall` string-dispatch over analyzer helper names; per-analysis `ReachedStats`; program-state traits `MarkedSymbols` and `DenotedSymbols`; `SymbolExpressor` reconstructs human-readable symbolic expressions; uses `SValExplainer`, taint APIs, issue hashing, and end-of-analysis reporting.
- Risks and study notes: several entry points intentionally produce diagnostics or crash (`clang_analyzer_crash`); behavior is tightly bound to exact helper function names and test harness expectations; `eval::Call` is used specifically so these helpers do not model real side effects.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/FuchsiaHandleChecker.cpp`
- Purpose and role: path-sensitive lifetime checker for Fuchsia `zx_handle_t` handles, reporting leaks, double releases, use-after-release, and releasing unowned handles.
- Important symbols and dependencies: `HandleState` (`MaybeAllocated`, `Allocated`, `Released`, `Escaped`, `Unowned`) plus optional `ErrorSym`; annotation helpers for `AcquireHandleAttr`, `ReleaseHandleAttr`, `UseHandleAttr`; program-state map `HStateMap`; hooks on pre/post call, dead symbols, pointer escape, and assume; diagnostics use note tags and acquisition-site recovery.
- Risks and study notes: modeling is name/annotation driven (`zx_handle_t`, `zx_status_t`, `"Fuchsia"`/`"FuchsiaUnowned"`); unknown calls conservatively escape by-value handles; `getFuchsiaHandleSymbols` only supports limited pointer/reference depth and structure scanning; `evalAssume` is critical because “maybe allocated” handles are resolved only when status symbols become constrained.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/GCDAntipatternChecker.cpp`
- Purpose and role: AST-only performance checker for a GCD anti-pattern where async callbacks are turned into sync behavior via semaphores or dispatch groups.
- Important symbols and dependencies: matcher builders `findGCDAntiPatternWithSemaphore` and `findGCDAntiPatternWithGroup`; `WarnAtNode` binds the `dispatch_*_wait` call for diagnostics; `isTest` suppresses likely test code by name heuristics.
- Risks and study notes: purely syntactic and heuristic, so false positives/negatives are expected; only specific API spellings are matched; test suppression is broad (`test`/`mock` substring checks) and intentionally non-semantic.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/GTestChecker.cpp`
- Purpose and role: models uninlined `testing::AssertionResult` constructors so gtest assertions preserve the boolean condition through constructor/copy-constructor chains and avoid false positives on the non-failing path.
- Important symbols and dependencies: cached identifiers `AssertionResultII` and `SuccessII`; `modelAssertionResultBoolConstructor`, `modelAssertionResultCopyConstructor`, `getAssertionResultSuccessFieldValue`, and `assumeValuesEqual`; runs only in `check::PostCall` and only when constructor bodies were not inlined.
- Risks and study notes: brittle by design to gtest internals (`AssertionResult` class name and `success_` field name/signatures); if field lookup or lvalue recovery fails, modeling silently degrades to no-op; registration is gated on `LangOptions::CPlusPlus`.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/GenericTaintChecker.cpp`
- Purpose and role: defines taint sources, propagators, filters, and sinks for the analyzer, and optionally emits “Use of Untrusted Data” reports when tainted data reaches sensitive operations.
- Important symbols and dependencies: `ArgSet`, `GenericTaintRule`, YAML-backed `TaintConfiguration` and `GenericTaintRuleParser`, `TaintArgsOnPostVisit` state, note tags for origin/propagation, large hardcoded `StaticTaintRules`, optional `DynamicTaintRules`, and extra logic for format strings, sockets, `stdin`, and `main` arguments in uncontrolled environments.
- Risks and study notes: rule coverage is curated and incomplete by nature; propagation for escaping pointers is conservative and shallow; reporting only happens when the reporter flavor is registered (`registerGenericTaintChecker`), while propagation can exist independently (`registerTaintPropagationChecker`); user YAML is validated only lightly and supplements, rather than structurally replacing, the built-in model.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/InnerPointerChecker.cpp`
- Purpose and role: tracks raw pointers into a container’s inner buffer, currently focused on `std::basic_string`, and marks them released when the container mutates or dies so allocator/lifetime checkers can catch use-after-free.
- Important symbols and dependencies: program-state `RawPtrMap` from container region to tracked pointer symbols; `InvalidatingMemberFunctions`, `InnerPointerAccessFunctions`, and `AddressofFunctions`; integration with `allocation_state::markReleased` and exported bug-report visitor helpers in `allocation_state`.
- Risks and study notes: modeling scope is narrow and string-centric (`c_str`, `data`, common mutators, destructor, non-const std ref args); invalidation through any non-const std reference is intentionally conservative; cleanup has to account for dead regions and `LazyCompoundVal`-backed temporaries.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/InterCheckerAPI.h`
- Purpose and role: tiny inter-checker bridge declaring `registerInnerPointerCheckerAux`, the MallocChecker-side registration needed by `InnerPointerChecker`.
- Important symbols and dependencies: only `CheckerManager` and the auxiliary registration hook are exposed.
- Risks and study notes: the file itself calls out the architectural smell; this is a coupling point between otherwise separate checkers, so changes here ripple into multi-checker registration/setup.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/InvalidatedIteratorChecker.cpp`
- Purpose and role: reports accesses through iterators whose modeled validity flag says they were invalidated.
- Important symbols and dependencies: uses iterator utilities from `Iterator.h`, especially `getIteratorPosition` and `isAccessOperator`; hooks both overloaded operator calls and direct AST operators/member access forms.
- Risks and study notes: it is a pure consumer of iterator state and depends on `IteratorModeling` or related producers having established positions/validity; only invalidated-position access is checked here, not range errors.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/Iterator.cpp`
- Purpose and role: shared iterator-analysis utility implementation: iterator-type detection, operator classification, state lookup/update, position creation/advancement, overflow bounding, and symbolic comparison.
- Important symbols and dependencies: `isIteratorType`/`isIterator` heuristics, `getIteratorPosition`/`setIteratorPosition`, `createIteratorPosition`, `advancePosition`, `assumeNoOverflow`, and `compare`; backed by program-state traits defined in `Iterator.h`.
- Risks and study notes: iterator recognition is heuristic and name-based; `advancePosition` only handles concrete integer distances; comparisons assume the analyzer can build `DefinedSVal` results; the overflow helper is important because many iterator offsets are conjured signed symbols.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/Iterator.h`
- Purpose and role: defines the shared iterator-state model used by multiple iterator checkers.
- Important symbols and dependencies: `IteratorPosition` (container, validity bit, symbolic offset), `ContainerData` (symbolic begin/end), marker classes and `ProgramStateTrait` specializations for `IteratorSymbolMap`, `IteratorRegionMap`, and `ContainerMap`, plus declarations for all shared helpers.
- Risks and study notes: the core model is intentionally abstract and minimal, so many behaviors depend on cooperating checkers interpreting the same symbols consistently; validity is a single bit, separate from range relations.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/IteratorModeling.cpp`
- Purpose and role: main modeling checker for iterator positions and relations across comparisons, increments/decrements, `std::advance`/`prev`/`next`, bindings, temporaries, and copy/move flows.
- Important symbols and dependencies: `IteratorModeling` hooks on post-call/post-stmt/bind/liveness; `AdvanceLikeFunctions`; core handlers such as `handleComparison`, `processComparison`, `handleRandomIncrOrDecr`, `assignToContainer`, `removeIteratorPosition`, and `relateSymbols`; uses `Iterator.h` state extensively.
- Risks and study notes: relation propagation is strongest for `==`/`!=`; container inference for returned iterators is heuristic (“first iterator argument of same desugared type”); inlined `std::advance` handling has a fallback heuristic (`noChangeInAdvance`) to patch missed modeling; dead-symbol cleanup must avoid dropping regions still referenced through `LazyCompoundVal`.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/IteratorRangeChecker.cpp`
- Purpose and role: reports range misuse of iterators, specifically dereferencing past-the-end iterators and moving iterators outside valid bounds.
- Important symbols and dependencies: consumes `IteratorPosition` and `ContainerData`; verifies dereference/increment/decrement/random advance plus `std::advance`/`prev`/`next`; helper predicates `isPastTheEnd`, `isAheadOfRange`, `isBehindPastTheEnd`, and `isZero` rely on symbolic comparisons from `Iterator.cpp`.
- Risks and study notes: checks only fire when begin/end symbols for the container are known; arithmetic validation depends on `advancePosition`, so non-concrete distances degrade coverage; diagnostics distinguish “ahead of range” vs “behind past-the-end”, which mirrors symbolic ordering rather than user terminology.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/IvarInvalidationChecker.cpp`
- Purpose and role: AST-based Objective-C annotation checker that verifies classes with invalidatable ivars declare/define invalidation methods and that those methods nil out or invalidate all required ivars/properties.
- Important symbols and dependencies: annotation strings `objc_instance_variable_invalidator` and `_partial`; `ChecksFilter` enables two logical checks; `IvarInvalidationCheckerImpl` builds tracked ivar sets plus property/ivar/accessor maps; `MethodCrawler` walks method bodies looking for nil assignments, property setter/getter use, or calls to invalidation methods.
- Risks and study notes: heavily heuristic around property-to-ivar matching (`property`, `_property`, synthesized ivars); trusts `[self invalidator]` as full invalidation and treats “set to zero/nil” as the signal; partial invalidators are accumulated first, then full invalidators are checked; this is source-structure analysis, not path-sensitive runtime reasoning.
