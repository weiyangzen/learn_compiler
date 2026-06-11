## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/LLVMConventionsChecker.cpp`
- Purpose: defines `LLVMConventionsChecker`, a mostly syntactic AST-based checker enforcing LLVM/Clang-specific conventions: `StringRef` lifetime safety and “AST nodes must not own heap-allocating fields”.
- Important symbols: `IsLLVMStringRef`, `IsStdString`, `IsStdVector`, `IsSmallVector`, `IsPartOfAST`; `StringRefCheckerVisitor` pattern-matches a specific initializer chain that binds `StringRef` to a temporary `std::string`; `ASTFieldVisitor` recursively walks field graphs and reports `std::vector`, `std::string`, or `llvm::SmallVector` storage inside Clang AST classes.
- Dependencies: Clang AST type APIs (`QualType`, `RecordDecl`, `TemplateSpecializationType`, `StmtVisitor`), Static Analyzer reporting APIs (`BugReporter`, `Checker`), and LLVM string/stream helpers (`SmallString`, `raw_svector_ostream`).
- Integration role: hooks `check::ASTDecl<CXXRecordDecl>` for class-layout inspection and `check::ASTCodeBody` for function-body scanning; registered through `registerLLVMConventionsChecker`.
- Risks: the `StringRef` check is a brittle shape match over exact AST node nesting and may miss equivalent lifetime bugs with slightly different construction patterns; `ASTFieldVisitor` recursively descends record fields without visible cycle protection, so correctness depends on benign AST field graphs; duplicate reports across translation units are explicitly acknowledged.
- Study notes: `InNamespace` intentionally only matches top-level namespaces; “part of AST” is inferred via inheritance from `clang::Stmt`, `clang::Type`, `clang::Decl`, or `clang::Attr`, so the heap-allocation rule propagates through subclass hierarchies.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/LocalizationChecker.cpp`
- Purpose: bundles three Apple-localizability checkers: `NonLocalizedStringChecker` (path-sensitive misuse of unlocalized strings), `EmptyLocalizationContextChecker` (missing translator comments in `NSLocalizedString`-style macros), and `PluralMisuseChecker` (heuristic misuse of singular/plural branching with localized strings).
- Important symbols: `LocalizedState` and `REGISTER_MAP_WITH_PROGRAMSTATE(LocalizedMemMap, ...)` encode localized vs nonlocalized string regions; `UIMethods`, `LSM`, and `LSF` are lazily initialized selector/function allowlists for APIs that require or produce localized strings; `IsAggressive` changes default assumptions for NSString-returning calls.
- Dependencies: heavy use of Objective-C AST (`ObjCMethodCall`, `ObjCStringLiteral`, `ObjCMessageExpr`, `ObjCImplementationDecl`), path-sensitive checker callbacks (`PreCall`, `PostCall`, `PreObjCMessage`, `PostObjCMessage`, `PostStmt`), bug visitors, and lexer/raw tokenization for macro reinspection.
- Integration role: `NonLocalizedStringChecker` propagates localization state through program state and reports on UI-facing APIs or annotated parameters; `EmptyLocalizationContextChecker` walks implementation bodies and re-lexes macro call sites to inspect the comment argument; `PluralMisuseChecker` is a body visitor looking for localized-string creation under plurality-checking control flow.
- Risks: the huge hard-coded selector tables are maintenance-heavy and platform-specific; localization inference is heuristic and can both under-report and over-report, especially around unknown NSString-producing APIs, annotations, and `IsAggressive`; `PluralMisuseChecker` only uses naming/constant heuristics (`plural`, `singular`, RHS `1` or `2`) and can misclassify ordinary conditionals.
- Study notes: `checkPostStmt(const ObjCStringLiteral *)` marks every Objective-C string literal nonlocalized by default; `reportLocalizationError` suppresses diagnostics in likely debug-only code via `isDebuggingContext`; the empty-comment check depends on macro expansion structure and explicitly calls out the lexer-based approach as a workaround.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MIGChecker.cpp`
- Purpose: implements a Mach Interface Generator calling-convention checker that detects deallocation of MIG-owned parameters on paths that return an error, which can yield caller-side double-deallocation/use-after-free.
- Important symbols: `Deallocators` is a `CallDescriptionMap<unsigned>` mapping known deallocation APIs to the consumed argument index; `ReleasedParameter` and `RefCountedParameters` are program-state traits; `getOriginParam` traces an `SVal` back to a top-frame parameter; `mayBeSuccess` treats `0` and `MIG_NO_REPLY` (`-305`) as non-error outcomes.
- Dependencies: path-sensitive call modeling (`CallDescription`, `CallEvent`, `CheckerContext`), AST attributes (`MIGServerRoutineAttr`), and generic call introspection via `AnyCall`.
- Integration role: `checkPostCall` marks when known destructor-like APIs consume a MIG parameter; `checkPreStmt<ReturnStmt>` and `checkEndFunction` both invoke `checkReturnAux` to catch error returns after such deallocation; registered as `MIGChecker`.
- Risks: coverage is intentionally narrow and only enforces one MIG rule; deallocator knowledge is hard-coded and incomplete by design; `checkReturnAux` relies on top-frame MIG entry detection and symbolic return reasoning, so unusual wrappers, blocks, or unsupported callees may evade detection.
- Study notes: reference-counted parameters are exempted once `os_ref_retain` is observed; superclass override lookup allows annotated base methods to mark derived methods as MIG server routines.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MPI-Checker/MPIBugReporter.cpp`
- Purpose: contains prebuilt MPI-specific diagnostic emitters for request-state misuse found by the path-sensitive MPI checker.
- Important symbols: `reportDoubleNonblocking`, `reportMissingWait`, `reportUnmatchedWait`; nested `RequestNodeVisitor::VisitNode` finds the earlier state transition where a request first became relevant and adds a path note.
- Dependencies: `MPIBugReporter.h`, analyzer bug reporting classes, `CallEvent`, `MemRegion`, and the `RequestMap` program state defined elsewhere.
- Integration role: this is the reporting layer used by `MPIChecker`; it converts abstract request-state failures into human-readable `PathSensitiveBugReport`s with source ranges and explanatory path pieces.
- Risks: `VisitNode` assumes `N->getFirstPred()` exists and that the request is still tracked at report time; the text is concise but state-model-specific, so any future request-state expansion must keep visitor logic synchronized.
- Study notes: diagnostics mark the request region interesting, which helps path pruning and report focus; only double-nonblocking and missing-wait reports attach the custom visitor.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MPI-Checker/MPIBugReporter.h`
- Purpose: declares the MPI bug-reporting helper and its nested path visitor.
- Important symbols: three `BugType` instances categorized under `"MPI Error"`; `RequestNodeVisitor` stores `RequestRegion`, `ErrorText`, and a one-shot `IsNodeFound` flag, with `Profile` keyed by the region.
- Dependencies: `MPITypes.h` for `Request`/`RequestMap`, Static Analyzer `BugType`/visitor APIs, and LLVM string support.
- Integration role: provides a stable reporting interface so `MPIChecker` can stay focused on state transitions rather than report assembly.
- Risks: the interface passes `const Request &Req` to report functions but visible implementation does not use it, so caller/reporting contracts are looser than they appear.
- Study notes: constructor requires a `CheckerBase` reference because `BugType` ownership is tied to the checker instance.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MPI-Checker/MPIChecker.cpp`
- Purpose: implements the MPI path-sensitive state machine that tracks `MPI_Request`-like memory regions across nonblocking calls and waits.
- Important symbols: `checkDoubleNonblocking` records `Request::State::Nonblocking` and reports reuse without an intervening wait; `checkUnmatchedWaits` marks regions as `Wait` and reports waits with no prior tracked nonblocking op; `checkMissingWaits` emits when a tracked nonblocking request region dies still unresolved; `topRegionUsedByWait` and `allRegionsUsedByWait` distinguish `MPI_Wait` vs `MPI_Waitall`.
- Dependencies: `MPIChecker.h`, `MPIFunctionClassifier`, analyzer dynamic-extent support via `getDynamicElementCount`, memory-region APIs (`ElementRegion`, `TypedRegion`), and program state `RequestMap`.
- Integration role: this is the main execution logic behind the MPI checker, invoked from `PreCall` and `DeadSymbols` hooks declared in the header and registered at file end.
- Risks: `MPI_Waitall` reasoning assumes a concrete dynamic element count and casts directly to `nonloc::ConcreteInt`, so symbolic or unknown extents may be fragile; only typed regions are tracked, which intentionally drops some cases; state is keyed by memory region identity, so alias-heavy request handling may reduce precision.
- Study notes: both error and non-error paths still update state; unmatched waits and missing waits share the same map cleanup flow, which keeps stale request entries from persisting.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MPI-Checker/MPIChecker.h`
- Purpose: declares `MPIChecker`, the checker entry point for MPI API usage verification.
- Important symbols: checker inherits `Checker<check::PreCall, check::DeadSymbols>`; inline `checkPreCall` performs lazy `dynamicInit` then runs unmatched-wait and double-nonblocking checks; inline `checkDeadSymbols` drives missing-wait detection; private helpers gather request regions for wait operations.
- Dependencies: `MPIBugReporter.h`, `MPITypes.h`, `MPIFunctionClassifier.h`, and path-sensitive analyzer call/context headers.
- Integration role: defines the checker’s public callback surface and owns long-lived per-translation-unit helpers: `FuncClassifier` and `BReporter`.
- Risks: lazy initialization uses `const_cast` on a `const std::unique_ptr<MPIFunctionClassifier>` member, which is deliberate but non-idiomatic; ordering in `checkPreCall` matters because wait handling runs before nonblocking handling.
- Study notes: constructor initializes `BReporter(*this)`, tying bug types to the checker instance; the classifier is created from `ASTContext`, so function name tables are context-bound rather than global.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MPI-Checker/MPIFunctionClassifier.cpp`
- Purpose: populates and queries MPI function-classification tables used by the checker to recognize MPI calls and subcategories.
- Important symbols: `identifierInit` delegates to `initPointToPointIdentifiers`, `initCollectiveIdentifiers`, and `initAdditionalIdentifiers`; vectors such as `MPIType`, `MPINonBlockingTypes`, `MPICollectiveTypes`, `MPICollToCollTypes`, etc. store `IdentifierInfo *`; query methods like `isNonBlockingType`, `isWaitType`, `isGatherType`, `isBcastType` are simple membership tests.
- Dependencies: the unseen header `MPIFunctionClassifier.h`, `ASTContext` identifier interning, and `llvm::is_contained`.
- Integration role: centralizes string-to-classification setup so the checker proper can remain identifier-driven instead of hard-coding names inline.
- Risks: coverage is explicit and finite, so unsupported MPI routines are invisible to the checker; initialization repeats many push-backs manually, which is easy to drift when APIs evolve.
- Study notes: `MPI_Wait` and `MPI_Waitall` are classified only in “additional identifiers”; several helpers distinguish semantic subfamilies beyond what current request-tracking visibly uses.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MPI-Checker/MPITypes.h`
- Purpose: defines the analyzer model types for MPI request tracking.
- Important symbols: `Request` wraps a small state enum `Nonblocking`/`Wait`, implements `Profile` and equality for persistent program-state storage; `RequestMap` is a tag type; `RequestMapImpl` is an `ImmutableMap<const MemRegion *, Request>`; `ProgramStateTrait<mpi::RequestMap>` installs the map into analyzer state.
- Dependencies: `MPIFunctionClassifier.h` and analyzer call-event headers are included, though this file’s visible logic mainly depends on `MemRegion`, `ImmutableMap`, and `FoldingSetNodeID`.
- Integration role: this header is the shared contract between `MPIChecker` and `MPIBugReporter` for representing request lifecycle in program state.
- Risks: the model is intentionally minimal and cannot encode richer MPI states such as completed/tested/cancelled requests without API changes.
- Study notes: keys are memory regions, not symbols, so the checker tracks request storage locations rather than abstract request identities.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MacOSKeychainAPIChecker.cpp`
- Purpose: path-sensitive checker for Keychain APIs that allocate password/data buffers which must be freed with matching Keychain deallocators rather than generic frees or mismatched APIs.
- Important symbols: `AllocationState` stores allocator index and return-status symbol; `AllocatedData` program-state map tracks allocated pointee symbols; `FunctionsToTrack` is the core configuration table covering valid allocators/deallocators, mistaken `free`, and `CFStringCreateWithBytesNoCopy` as a “possible” consumer; `getAsPointeeSymbol`, `getTrackedFunctionIndex`, `generateDeallocatorMismatchReport`, `generateAllocatedDataNotReleasedReport`, and `SecKeychainBugVisitor` implement tracking and diagnostics.
- Dependencies: Static Analyzer pre/post-call, dead-symbol, pointer-escape, and assumption hooks; store and constraint managers; `SymbolDerived`/`SymbolConjured` behavior; LLVM support streams.
- Integration role: `checkPreStmt` catches double-allocation, mismatched frees, invalid frees, and special handling for `CFStringCreateWithBytesNoCopy`; `checkPostStmt` starts tracking successful allocator out-parameters; `evalAssume` drops tracked allocations on error-return branches; `checkDeadSymbols` emits leak-style “missing free” reports; `checkPointerEscape` cleans up on conservative invalidation.
- Risks: behavior is table-driven and API-name exact; `evalAssume` only recognizes restricted return-code comparison patterns; pointer-escape logic contains an explicitly acknowledged overfitted branch (`if (!Call || Call->getDecl()) return State;`), so conservative-eval cleanup is somewhat fragile.
- Study notes: unlike malloc-style checkers, tracked allocations come from out-parameters rather than direct returns; symbol dependency on the allocator’s return status preserves enough path context to suppress diagnostics on error returns.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MacOSXAPIChecker.cpp`
- Purpose: small Apple API misuse checker currently focused on improper `dispatch_once`/`dispatch_once_f` predicate storage.
- Important symbols: `BT_dispatchOnce`; `getParentIvarRegion` climbs super-regions to find enclosing Objective-C ivars; `CheckDispatchOnce` inspects the first argument’s memory region and diagnoses stack, heap, local/block, or ivar-backed transient predicate storage; `checkPreStmt` dispatches by callee name through `llvm::StringSwitch`.
- Dependencies: AST attrs, analyzer pre-call checking/reporting APIs, memory-region hierarchy, and LLVM string formatting utilities.
- Integration role: acts as a lightweight front-end API checker registered as `MacOSXAPIChecker`; it emits a single report type in pre-statement analysis.
- Risks: only direct callee names in the hard-coded switch are checked; behavior around macro wrappers is handled only for leading underscore trimming; unknown-space regions are sometimes ignored to avoid false positives, so some real issues may be skipped.
- Study notes: globals and static locals are intentionally exempt; diagnostics attempt to tailor wording and suggest `static` when the predicate is a local variable, which makes this checker more user-guidance-oriented than stateful.
