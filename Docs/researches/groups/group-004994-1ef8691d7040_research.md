## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MallocChecker.cpp`
- Purpose: core dynamic-memory modeling backend for Clang Static Analyzer. It tracks allocation, reallocation, deallocation, leak/use-after-free/double-free/mismatched-free states, and exposes multiple frontends (`MallocChecker`, `NewDeleteChecker`, `NewDeleteLeaksChecker`, `MismatchedDeallocatorChecker`, `InnerPointerChecker`, `TaintedAllocChecker`).
- Important symbols/state: `AllocationFamily`/`AllocationFamilyKind`, `RefState`, `RegionState` map, `ReallocPairs`, `ReallocSizeZeroSymbols`, `FreeReturnValue`; large `CallDescriptionMap`s route libc/C++/GLib/kernel allocation APIs to modeling callbacks; `MallocBugVisitor` and `NoMemOwnershipChangeVisitor` enrich diagnostics.
- Dependencies/integration: tightly coupled to path-sensitive engine APIs (`ProgramState`, `CheckerContext`, `CallEvent`, symbol/region modeling), taint API, ownership attributes, and `InnerPointerChecker.cpp` through exported `allocation_state::markReleased()` and `registerInnerPointerCheckerAux()`. Registration also exposes hidden modeling checker `unix.DynamicMemoryModeling`.
- Configuration/behavior: options `Optimistic` and `AddNoOwnershipChangeNotes` are read from analyzer options; hardcoded handling exists for `malloc`/`calloc`/`realloc`, `new`/`delete`, `alloca`, GLib allocators, BSD/Linux kernel zeroing flags, `getline/getdelim`, ObjC “NoCopy” ownership, and smart-pointer escape heuristics.
- Risks/study notes: this is a large monolithic checker with many heuristics and name-based allowlists; false-positive suppression depends on escape reasoning, region identity, and hardcoded API knowledge. For study, trace the main control flow through `evalCall()`, `checkPreCall()`, `checkPostCall()`, `checkPointerEscapeAux()`, `checkDeadSymbols()`, and the `MallocMemAux`/`FreeMemAux`/`ReallocMemAux` trio.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MallocSizeofChecker.cpp`
- Purpose: AST-only checker that finds `malloc`/`calloc`/`realloc` results converted to pointer types whose allocation-size `sizeof(...)` operand does not match the destination pointee type.
- Important symbols: `CastedAllocFinder` records casted allocation calls and their context; `SizeofFinder` extracts `sizeof` uses from integral arguments; `typesCompatible()` and `compatibleWithArrayType()` implement relaxed matching rules for pointers and arrays.
- Dependencies/integration: runs as `check::ASTCodeBody`, uses direct-callee name matching on `malloc`/`calloc`/`realloc`, and emits `EmitBasicReport` diagnostics in `UnixAPI`.
- Risks/study notes: deliberately narrow heuristic. It only handles direct calls, integral arguments containing exactly one `sizeof`, and explicit casts or variable initializers visible in the AST; wrappers, multi-`sizeof` expressions, and macro-heavy forms are mostly ignored.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MismatchedIteratorChecker.cpp`
- Purpose: detects STL iterator misuse where an iterator from one container is used with another container, or where two iterators expected to belong to the same container do not.
- Important symbols: `verifyMatch()` compares either iterator-vs-container or iterator-vs-iterator using iterator modeling from `Iterator.h`; `checkPreCall()` covers comparison operators, container member APIs (`erase`, `insert`, `emplace`), constructors with `first`/`last`, and templated free functions; `checkPreStmt()` also checks direct comparison operators.
- Dependencies/integration: relies heavily on `Iterator.h` helpers such as `isIteratorType()`, `getIteratorPosition()`, and API classifiers like `isEraseCall()`/`isInsertCall()`. Diagnostics are path-sensitive `PathSensitiveBugReport`s under “Misuse of STL APIs”.
- Risks/study notes: it intentionally skips conjured symbolic container regions to avoid false positives, so it trades coverage for conservatism. The checker is only as strong as the iterator state produced elsewhere.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MmapWriteExecChecker.cpp`
- Purpose: security checker for `mmap`/`mprotect` that warns when protection flags contain both write and execute bits.
- Important symbols/config: `MmapFn` and `MprotectFn` `CallDescription`s, `ProtRead`/`ProtWrite`/`ProtExec` mutable cached constants, `checkASTDecl()` macro-expands `PROT_*` from the preprocessor, and `checkPreCall()` inspects argument 2.
- Dependencies/integration: combines a translation-unit setup pass with path-sensitive call checking; uses `tryExpandAsInteger()` and only reports when the protection argument is a concrete integer.
- Risks/study notes: limited to constant-folded flags and defaults to hardcoded Linux/POSIX-like values if macros are unavailable. Symbolic flag combinations or wrapper APIs are out of scope.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/Move.h`
- Purpose: tiny inter-checker API for querying whether a region is currently known to be moved-from.
- Important symbols: `move::isMovedFrom(ProgramStateRef, const MemRegion *)`.
- Dependencies/integration: header only exposes the query; implementation lives in `MoveChecker.cpp` via a program-state map.
- Risks/study notes: this is intentionally minimal. Any consumer depends on `MoveChecker`’s region-tracking semantics rather than a richer abstract state.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MoveChecker.cpp`
- Purpose: path-sensitive use-after-move checker for C++ objects, covering method calls, copies, repeated moves, and smart-pointer dereference after move.
- Important symbols/state: `TrackedRegionMap` stores `RegionState` (`Moved`/`Reported`); `AggressivenessKind` is configured from checker option `WarnOn`; `classifyObject()` separates local objects, known STL-safe classes, STL smart pointers, and generic STL-unsafe classes; `modelUse()` and `MovedBugVisitor` drive reporting.
- Dependencies/integration: hooks `PreCall`, `PostCall`, `DeadSymbols`, and `RegionChanges`; defines the `move::isMovedFrom()` API; relies on AST class/method inspection, region invalidation, and stack-frame context to suppress warnings in move-safe contexts and reset-like methods.
- Risks/study notes: much of the behavior is heuristic and name-based (`shared_ptr`, `optional`, `reset`, `clear`, etc.). Precision depends on correct region invalidation and object classification; aggressive mode can widen false positives, while default mode intentionally limits coverage.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NSAutoreleasePoolChecker.cpp`
- Purpose: Objective-C checker that warns on sending `-release` to `NSAutoreleasePool`, recommending `-drain` for garbage-collection compatibility.
- Important symbols: single `BugType`, cached selector `releaseS`, and `checkPreObjCMessage()` filtering by receiver interface name and selector.
- Dependencies/integration: path-sensitive message checker, but logically flow-insensitive; registration is gated by `LangOptions::getGC() != NonGC`.
- Risks/study notes: very targeted and historically Apple/GC-specific. Relevance is narrow, but the file is a simple example of ObjC message filtering and report emission.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NSErrorChecker.cpp`
- Purpose: bundles Apple-convention checks around `NSError**`/`CFErrorRef*`: void-return APIs that take error out-parameters, plus null-dereference risks when storing through such out-parameters.
- Important symbols: `NSErrorMethodChecker`, `CFErrorFunctionChecker`, and checker family `NSOrCFErrorDerefChecker`; program-state traits `NSErrorOut` and `CFErrorOut`; helper predicates `IsNSError()` and `IsCFError()`.
- Dependencies/integration: mixes AST-only declaration validation with path-sensitive `check::Location` and `ImplicitNullDerefEvent` handling. The deref checker tags symbols loaded from stack argument regions, then reports later if a store goes through a possibly null out-parameter.
- Configuration/registration: macro-based registration combines multiple frontend pieces under the user-facing `NSError` and `CFError` checker names.
- Risks/study notes: the flow-sensitive part depends on recovering parameter types from `SVal`/stack regions and on implicit-null-deref event dispatch from other engine code. It is convention-driven, not semantic proof of API misuse.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NoOwnershipChangeVisitor.cpp`
- Purpose: implementation of a reusable bug-report visitor that explains paths where ownership of a resource did not change across a call.
- Important symbols: `OwnershipBindingsHandler` walks store bindings to collect “owners” of a tracked symbol; `getOwnersAtNode()`, `getFunctionName()`, `wasModifiedInFunction()`, and `maybeEmitNoteForParameters()` provide the core logic.
- Dependencies/integration: built on `StoreManager::BindingsHandler`, `NoStateChangeFuncVisitor`, `CallEvent`, and exploded-graph state comparison. It is used by `MallocChecker`’s `NoMemOwnershipChangeVisitor`.
- Risks/study notes: ownership inference is heuristic. `wasModifiedInFunction()` only checks resource-state changes and whether owner sets shrink in a subset-safe way; dead-store pruning can affect observable owners.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NoOwnershipChangeVisitor.h`
- Purpose: abstract interface for “no ownership change” path visitors used to annotate bug traces when a call neither frees nor stores a resource.
- Important symbols: abstract hooks `doesFnIntendToHandleOwnership()`, `hasResourceStateChanged()`, and `emitNote()`; final dispatch through `maybeEmitNoteForParameters()`; `OwnerSet` typedef and stored `Sym`/`Checker`.
- Dependencies/integration: derives from `NoStateChangeFuncVisitor` with `TrackingKind::Thorough`; intended for specialized subclasses such as the malloc-family visitor.
- Risks/study notes: ObjC `self` and C++ `this` note generation are explicitly unimplemented (`TODO` returning `nullptr`), so current usefulness is strongest for parameter-passing cases.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NoReturnFunctionChecker.cpp`
- Purpose: stops path exploration after calls/messages known not to return.
- Important symbols: `checkPostCall()` recognizes `AnalyzerNoReturnAttr`, language `noreturn`, callee function type ext-info, and a hardcoded list of well-known terminating C functions; `checkPostObjCMessage()` handles `AnalyzerNoReturnAttr` and two `NSAssertionHandler` selectors.
- Dependencies/integration: post-call/post-message checker that emits sink nodes rather than bug reports; uses selector helpers and function type metadata.
- Risks/study notes: coverage partly depends on hardcoded names and special cases. The ObjC path explicitly avoids broader dynamic-dispatch assumptions, so only well-known handlers are modeled.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NonNullParamChecker.cpp`
- Purpose: checks null passed to parameters that are explicitly `nonnull` or are references, and adds non-null assumptions for annotated parameters at function entry.
- Important symbols: `getNonNullAttrs()` synthesizes per-parameter bitvectors from function-level and parameter-level `NonNullAttr`; `checkPreCall()` reports direct violations and dispatches `ImplicitNullDerefEvent` for possible null-reference formation; `checkBeginFunction()` constrains top-frame annotated pointer parameters to non-null.
- Dependencies/integration: uses `AnyCall`, `CallEvent`, constraint manager dual assumptions, and event dispatch consumed by other checkers such as the NSError/CFError null-out-param logic.
- Risks/study notes: the checker only acts on defined symbolic values, has limited transparent-union support, and intentionally assumes developer annotations are trustworthy to reduce duplicate later diagnostics.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NonnullGlobalConstantsChecker.cpp`
- Purpose: assumes certain constant global pointers are non-null to improve analysis precision for framework-style extern constants defined in other translation units.
- Important symbols: cached identifiers for `NSString`, `CFStringRef`, `CFBooleanRef`, `CFNullRef`; `isGlobalConstString()` inspects `VarRegion` globals, const qualification, typedef and attributed-type chains; `isNonnullType()` recognizes supported families.
- Dependencies/integration: `checkLocation()` triggers only on loads, fetches the loaded value, and adds a non-null constraint when the global matches the whitelist.
- Risks/study notes: this is intentionally opinionated and narrow. It only covers a few string/CF constant shapes (`char *const`, `NSString* const`, certain CF typedefs) and may miss equivalent custom APIs or non-load contexts.
