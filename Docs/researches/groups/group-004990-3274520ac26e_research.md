## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CStringChecker.cpp`
- Purpose: path-sensitive modeling and bug reporting for C/POSIX string/memory APIs plus a small amount of C++ `std::copy` handling. It is both a modeling backend (`registerCStringModeling`) and a family of frontends (`NullArg`, `OutOfBounds`, `BufferOverlap`, `NotNullTerm`, `UninitializedRead`).
- Important symbols/config: `CStringChecker` implements `eval::Call`, statement/symbol/region callbacks, and a `CallDescriptionMap<FnCheck>` dispatch table for libc/string APIs. `REGISTER_MAP_WITH_PROGRAMSTATE(CStringLength, const MemRegion *, SVal)` stores inferred string lengths across the symbolic state.
- Dependencies: deep integration with analyzer core abstractions: `ProgramStateRef`, `SVal`, `MemRegion`, `DynamicExtent`, invalidation traits, bug reporter visitors, and `CallDescription`. It also relies on `InterCheckerAPI.h` and `BugReporterVisitors.h` for cross-checker/state reporting behavior.
- Integration role: models return values, null/bounds/overlap preconditions, source/destination invalidation, and post-call string-length facts. Other checkers can depend on this modeling even with reporting frontends disabled.
- Risks: several comments explicitly note precision/consistency gaps. Proven OOB/overlap sometimes returns the original state when the frontend is disabled, so analysis may continue along UB paths. String-length tracking ignores some region kinds, embedded NULs, many partial writes, and falls back to unknown/invalidation often. `memset` modeling is intentionally narrow.
- Study notes: the core reusable helpers are `checkNonNull`, `CheckLocation`, `CheckBufferAccess`, `CheckOverlap`, `getCStringLength`, and the invalidation helpers. `evalStrcpyCommon` is the densest function: it unifies `strcpy`/`strncpy`/`stpcpy`/`strlcpy`/`strcat`/`strncat`/`strlcat` behavior, overflow checks, return modeling, and final length propagation.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CStringSyntaxChecker.cpp`
- Purpose: flow-insensitive AST checker for common size-argument anti-patterns in `strncat`, `strlcpy`, and `strlcat`.
- Important symbols/config: `WalkAST` uses `StmtVisitor` and helpers `sameDecl`, `isSizeof`, `isStrlen`, `isOne`, `containsBadStrncatPattern`, and `containsBadStrlcpyStrlcatPattern`. `CStringSyntaxChecker` hooks `check::ASTCodeBody`.
- Dependencies: AST-only machinery (`CallExpr`, `UnaryExprOrTypeTraitExpr`, `BinaryOperator`, `DeclRefExpr`) plus `CheckerContext::isCLibraryFunction` for callee identification and `BugReporter` for direct basic reports.
- Integration role: complements `CStringChecker.cpp` by catching suspicious source patterns before symbolic execution matters. It does not model state; it flags recognizable misuse idioms.
- Risks: heuristics are intentionally narrow. It mostly recognizes declaration-based expressions and integer literals, so aliases, macros, casts, nontrivial arithmetic, and non-`DeclRefExpr` destinations may evade detection. Pointer arithmetic handling in `containsBadStrlcpyStrlcatPattern` is simple and only looks for `dst + literal`.
- Study notes: this checker is pattern-matching advice, not semantic proof. The emitted diagnostics are phrased as “anti-pattern” warnings with concrete replacement suggestions.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CXXDeleteChecker.cpp`
- Purpose: two C++ delete-related checkers built on a shared `CXXDeleteChecker` base: deleting polymorphic objects through a base pointer without a virtual destructor, and array-delete through an incorrect base type.
- Important symbols/config: `CXXDeleteChecker::checkPreStmt` filters `CXXDeleteExpr` to built-in `delete`/`delete[]`, extracts `TypedValueRegion` and `SymbolicRegion`, then dispatches to `checkTypedDeleteExpr`. `PtrCastVisitor` adds a path note at the cast site that converted derived-to-base.
- Dependencies: analyzer pre-statement hook, `MemRegion` type information, `BugReporterVisitor`, and C++ AST type APIs like `getAsCXXRecordDecl()`, `isDerivedFrom()`, and destructor virtuality.
- Integration role: path-sensitive delete validation with notes that explain where the problematic base conversion occurred, which is stronger than simple frontend warnings because it compares dynamic and static types at destruction time.
- Risks: only works when the deleted expression resolves to a typed base region backed by a symbolic derived region. Reference-type caveats are called out in `PtrCastVisitor`. If type definitions are absent, or region recovery fails, the checker silently skips.
- Study notes: the two concrete subclasses differ only in predicate/message generation; the shared structure is minimal and easy to trace.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CXXSelfAssignmentChecker.cpp`
- Purpose: force analysis of copy/move assignment operators along both self-assignment and non-self-assignment paths.
- Important symbols/config: `CXXSelfAssignmentChecker` uses `check::BeginFunction`; in assignment operators it binds parameter 0 either to `this` or to its original value, then emits two transitions tagged with explanatory notes.
- Dependencies: `CXXMethodDecl` classification (`isCopyAssignmentOperator`, `isMoveAssignmentOperator`), `ProgramStateRef::bindLoc`, and note-tag support in `CheckerContext`.
- Integration role: this checker does not diagnose directly. It is a path-splitting enabler so other checkers can detect issues that only appear under aliasing with `*this`.
- Risks: only top-frame methods are considered, so inlined/operator wrapper scenarios are ignored. It assumes the first parameter is the assignment source, which is correct for canonical assignment operators but keeps the checker narrow by design.
- Study notes: this is a pure analysis-scheduler checker; useful to remember when investigating why assignment operators get duplicated paths in reports.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CallAndMessageChecker.cpp`
- Purpose: builtin checker for bad calls and Objective-C messages: null/undef function pointers, null/undef C++ `this`, too few arguments, uninitialized arguments, uninitialized pointee payloads, undef ObjC receivers, and nil-receiver result hazards.
- Important symbols/config: `CallAndMessageChecker::CheckKind` enumerates independently configurable warning groups. `ChecksEnabled[]` and `ArgPointeeInitializednessComplete` are loaded from analyzer options in `registerCallAndMessageChecker`.
- Dependencies: many analyzer subsystems: call-event hierarchy (`CallEvent`, `CXXInstanceCall`, `CXXDeallocatorCall`, `ObjCMethodCall`), `BugReporter`, state assumptions, `LazyCompoundVal`, store/region managers, and target triple logic for nil-message return conventions.
- Integration role: central pre-call gatekeeper. It either reports and terminates, sinks silently when the corresponding warning is disabled, or records assumptions via `C.addTransition(State)`. It also models safe zero results for some Objective-C nil messages.
- Risks: behavior changes materially when options are disabled; some invalid paths are sunk without a visible report. Struct-field uninitializedness checks depend on lazy compound values and can miss cases. Nil-message modeling is architecture-sensitive and intentionally conservative for consumed expressions.
- Study notes: `PreVisitProcessArg` and `uninitRefOrPointer` are the main value-validation helpers. `FunctionsWithInOutPtrParam` is a noteworthy special-case table for C library APIs whose pointer parameters may be partially initialized.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CastToStructChecker.cpp`
- Purpose: AST-only checker for suspicious pointer casts to struct/class pointers, especially casting non-record pointers to record pointers and widening casts to larger record layouts.
- Important symbols/config: `CastToStructVisitor` derives from `DynamicRecursiveASTVisitor` and implements all logic in `VisitCastExpr`. `CastToStructChecker` runs it via `check::ASTCodeBody`.
- Dependencies: canonical type inspection (`PointerType`, record/incomplete/reference checks), unary/address-of patterns, and `BugReporter::EmitBasicReport`.
- Integration role: flow-insensitive CWE-588 style checker that flags likely layout-mismatch bugs without requiring path analysis.
- Risks: deliberately permissive for `void *`, incomplete types, non-address-of expressions, and reference-backed values. Widening detection compares static bit widths only; it does not reason about provenance, aliasing guarantees, or custom serialization layouts.
- Study notes: there are effectively two diagnostics: “cast from non-struct type to struct type” and “widening cast to struct type”. Both are source-pattern warnings, not proof of invalid access.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CastValueChecker.cpp`
- Purpose: model LLVM/Clang-style custom RTTI helpers such as `llvm::cast`, `dyn_cast`, `cast_or_null`, `dyn_cast_or_null`, `llvm::isa`, `isa_and_nonnull`, and Clang `castAs`/`getAs`.
- Important symbols/config: `CastValueChecker` uses `eval::Call` plus `check::DeadSymbols`. `CDM` maps known helper names to callback/kind pairs. The checker relies on analyzer dynamic-cast metadata via `getDynamicCastInfo`, `setDynamicTypeAndCastInfo`, and `removeDeadCasts`.
- Dependencies: `CallDescriptionMap`, call-event typing, `DynamicType.h`, template-specialization introspection, and note tags to explain cast assumptions.
- Integration role: injects symbolic branches for successful/failed casts and `isa` truth values, improving precision for codebases using custom RTTI instead of C++ RTTI. It also prunes infeasible states when prior cast information contradicts the current branch.
- Risks: file-level TODOs matter: only one successful cast relation is modeled strongly, and the checker does not reconcile multiple likely dynamic types. Coverage is limited to hardcoded helper names/signatures. If call signatures differ or template metadata is unavailable, it bails out.
- Study notes: `addCastTransition` and `addInstanceOfTransition` are the core engines. The checker’s value is mostly in state enrichment and path splitting, not user-facing diagnostics.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CheckObjCDealloc.cpp`
- Purpose: Objective-C manual-retain-release checker for `-dealloc`, focused on synthesized property-backed ivars. It warns about missing releases, extra releases, and calling `-dealloc` directly on retained ivars.
- Important symbols/config: `ReleaseRequirement` classifies ivars as `MustRelease`, `MustNotReleaseDirectly`, or `Unknown`. `REGISTER_MAP_WITH_PROGRAMSTATE(UnreleasedIvarMap, SymbolRef, SymbolSet)` tracks, per object instance symbol, which ivar-loaded symbols still require release.
- Dependencies: heavy ObjC AST/analyzer integration: property implementation declarations, selector/identifier interning, message/call hooks, `eval::Assume`, pointer-escape handling, and target/platform checks. Registration is gated off under GC-only or ARC.
- Integration role: mixes AST validation (`checkASTDecl` for missing `-dealloc`) with path-sensitive tracking inside deallocation bodies and callees. It accounts for direct `release`, property-nilling, `_Block_release`, assumptions to nil, and conservative escape removal.
- Risks: intentionally specialized to synthesized retainable properties under MRR. Behavior includes framework-specific exceptions (`NSObject`, `SenTestCase`/`XCTestCase`, `CIFilter`, nib-loaded outlets on macOS), so portability of conclusions is limited. The checker reasons from loaded symbols, so unusual storage/update patterns may evade tracking.
- Study notes: the main mental model is “start `-dealloc` with a set of ivar values that must be released; remove items as evidence appears; report leftovers before/at `[super dealloc]` or function exit.” `diagnoseExtraRelease` and `diagnoseMistakenDealloc` are separate from the tracked-set mechanism.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CheckObjCInstMethSignature.cpp`
- Purpose: flow-insensitive check that a subclass implementation does not redefine an inherited instance method with an incompatible return type.
- Important symbols/config: `AreTypesCompatible` treats pointer-vs-pointer return types as compatible without deeper subtype checks; `CompareReturnTypes` emits the report; `CheckObjCInstMethSignature` builds a `DenseMap<Selector, ObjCMethodDecl*>` for subclass instance methods and walks superclasses.
- Dependencies: ObjC AST hierarchy (`ObjCImplementationDecl`, `ObjCInterfaceDecl`, `ObjCMethodDecl`), `ASTContext::typesAreCompatible`, and `BugReporter`.
- Integration role: class-hierarchy audit at AST time, independent of path sensitivity.
- Risks: only return types are checked; parameter types and pointer subtype correctness are intentionally skipped. Because all pointer return types are treated as compatible, it may miss real API contract violations in pointer hierarchies.
- Study notes: this checker is small and deterministic. The main limitation is the simplified compatibility test, documented directly in `AreTypesCompatible`.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CheckPlacementNew.cpp`
- Purpose: diagnose misuse of the reserved global placement `new` when provided storage is too small or insufficiently aligned.
- Important symbols/config: `PlacementNewChecker` hooks `check::PreStmt<CXXNewExpr>`. It only analyzes default placement new (`isReservedGlobalPlacementOperator()`). Two bug types: insufficient storage (`SBT`) and bad alignment (`ABT`).
- Dependencies: symbolic extent APIs (`getDynamicExtentWithOffset`), AST type size/alignment queries, `MemRegion` subclasses (`VarRegion`, `FieldRegion`, `ElementRegion`), and bugreporter value tracking.
- Integration role: low-level memory-layout check useful for ABI-sensitive C++ code. It combines concrete size comparison with region-based alignment reasoning, including offsets into arrays/fields.
- Risks: capacity checks only fire when both target size and place size are concrete. Alignment logic is region-shape dependent and may skip symbolic offsets or non-region placement expressions. The checker reports but does not refine state after diagnosis.
- Study notes: `getExtentSizeOfNewTarget` handles array/object allocation size computation; alignment handling is split by region kind. The checker is intentionally narrow to built-in placement new, avoiding custom overload semantics.
