## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/VLASizeChecker.cpp`
- Purpose: path-sensitive checker for dangerous VLA declarations and `sizeof(VLA)` uses. It validates each VLA dimension, diagnoses undefined/zero/negative/overflowing sizes, and sets dynamic extent for VLA-backed regions.
- Important symbols: `VLASizeChecker`, `checkVLA`, `checkVLAIndexSize`, `reportBug`, `reportTaintBug`, `VLASize_Kind`. Two `BugType`s separate generic VLA issues from tainted-data diagnostics.
- Dependencies: `CheckerContext`, `ProgramStateRef`, `SValBuilder`, `DynamicExtent`, taint APIs (`isTainted`, `getTaintedSymbols`), and AST `VariableArrayType`.
- Integration role: runs on `PreStmt<DeclStmt>` and `PreStmt<UnaryExprOrTypeTraitExpr>`. For declarations it computes total byte extent and stores it with `setDynamicExtent`; for `sizeof(type)` it only validates the VLA dimensions and updates state assumptions.
- Risks: `checkVLAIndexSize` returns `nullptr` for `SizeV.isUnknown()`, so analysis stops exploring rather than preserving state; overflow detection only works when dimensions are concretely known; a known zero index causes early termination due to an `assume`/`getKnownValue` mismatch workaround.
- Study notes: the VLA walk intentionally collects all dimensions until the innermost variably modified type; byte-size multiplication is done in `size_t` space, not source integer type space.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/VforkChecker.cpp`
- Purpose: models the post-`vfork()` child process restrictions and reports writes, function calls, and returns that are unsafe in the child.
- Important symbols: `VforkChecker`, state trait `VforkResultRegion`, sentinels `VFORK_RESULT_INVALID` and `VFORK_RESULT_NONE`, helper methods `isChildProcess`, `isVforkCall`, `isCallExplicitelyAllowed`, `reportBug`.
- Dependencies: path-sensitive checker callbacks `PreCall`, `PostCall`, `Bind`, `PreStmt<ReturnStmt>`; `parseAssignment` from checker helpers; `CallEvent`; `ProgramState` traits.
- Integration role: `checkPostCall` splits execution into parent/nonzero and child/zero branches after `vfork`; child state records the only region that may be written safely, namely the lvalue that receives the `vfork` result.
- Risks: allowlist is name-based and hard-coded to a small libc set; writes are judged at region granularity and may miss aliasing subtleties; `vfork` detection requires a recognized C library function named exactly `vfork`.
- Study notes: the checker treats “child process” as any state where `VforkResultRegion != VFORK_RESULT_INVALID`, so `VFORK_RESULT_NONE` means child branch with no assignment target.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/VirtualCallChecker.cpp`
- Purpose: warns on virtual dispatch during construction/destruction, distinguishing pure virtual UB from non-pure calls that silently bypass dynamic dispatch.
- Important symbols: `VirtualCallChecker`, `ObjectState`, `CtorDtorMap`, `PureChecker`, `ImpureChecker`, `ShowFixIts`, `isVirtualCall`, `registerCtorDtorCallInState`.
- Dependencies: `CXXMemberCall`, `CallExpr`, `CXXMethodDecl`, `FinalAttr`, checker family callbacks `BeginFunction`, `EndFunction`, `PreCall`.
- Integration role: constructor/destructor entry records `this` region in `CtorDtorMap`; member-call handling checks whether the receiver region is currently under construction/destruction and emits a bug accordingly.
- Risks: fix-it insertion of `Base::` is explicitly approximate and may be wrong for indirect callees; region tracking is keyed on `this` memregion and assumes stable identity through the relevant stack frame.
- Study notes: `isVirtualCall` suppresses warnings for qualified calls, `final` methods/classes, and calls on bases whose best dynamic class is marked `final`; pure calls get fatal error nodes, impure calls non-fatal ones.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/ASTUtils.cpp`
- Purpose: shared AST heuristics for WebKit-specific lifetime/safety checkers, especially pointer-origin tracing and “safe argument” classification.
- Important symbols: `tryToFindPtrOrigin`, `isASafeCallArg`, `isNullPtr`, `isConstOwnerPtrMemberExpr`, `isExprToGetCheckedPtrCapableMember`, `isAllocInit`, `EnsureFunctionAnalysis::isACallToEnsureFn`.
- Dependencies: WebKit pointer semantics helpers from `PtrTypesSemantics.h`, many Clang AST node types across C++, ObjC, templates, and expression wrappers.
- Integration role: centralizes complex “peel through expression wrappers and safe transformations” logic so multiple WebKit checkers can reuse identical lifetime reasoning.
- Risks: several comments note heuristic behavior and false-negative risk, especially cast peeling and broad acceptance of unary operators; behavior is intentionally permissive to encode coding-guideline exceptions rather than formal ownership semantics.
- Study notes: `tryToFindPtrOrigin` is callback-driven and can either stop at the first safe/refcounted object or continue through safe-pointer wrappers; `EnsureFunctionAnalysis` caches per-callee results and only treats non-virtual member calls whose bodies return `nullptr` or const owner-pointer members as “ensure” functions.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/ASTUtils.h`
- Purpose: declaration surface for WebKit AST/lifetime utilities shared by multiple checkers.
- Important symbols: prototypes for `tryToFindPtrOrigin`, `isASafeCallArg`, `isNullPtr`, `isConstOwnerPtrMemberExpr`, `isExprToGetCheckedPtrCapableMember`, `isAllocInit`, `EnsureFunctionAnalysis`, and template `safeGetName`.
- Dependencies: minimal AST forward declarations plus LLVM casting/APInt support and standard function/string utilities.
- Integration role: this header defines the cross-checker contract for origin tracing and safety classification. `safeGetName` is especially widely reused to avoid assertions on operator names.
- Risks: comments describe heuristic, not sound, semantics; consumers must handle `std::optional<bool>` and callback semantics carefully.
- Study notes: `safeGetName` intentionally returns `""` for non-identifier declarations, preventing accidental assertion failures from `getName()` on operator-style names.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/DiagOutputUtils.h`
- Purpose: tiny formatting helpers for checker diagnostics.
- Important symbols: `printQuotedQualifiedName`, `printQuotedName`.
- Dependencies: `NamedDecl::getNameForDiagnostic`, `raw_ostream`, AST printing policy from the declaration’s `ASTContext`.
- Integration role: normalizes wording and quoting across WebKit checker bug messages.
- Risks: templated helpers assume `NamedDeclDerivedT` supports `->getNameForDiagnostic`; misuse would fail at compile time.
- Study notes: qualified vs unqualified naming is chosen explicitly by the helper, which keeps caller code terse.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/ForwardDeclChecker.cpp`
- Purpose: AST-only WebKit checker that flags forward-declared pointee/interface types used in members, locals, receivers, and call parameters where full definitions are required by project rules.
- Important symbols: `ForwardDeclChecker`, `visitTypedef`, `isUnknownType`, `visitRecordDecl`, `visitVarDecl`, `visitCallExpr`, `visitConstructExpr`, `visitObjCMessageExpr`, `reportBug`.
- Dependencies: `RetainTypeChecker` to exempt unretained Cocoa/CF cases, `RecursiveASTVisitor`, `PtrTypesSemantics`, `DiagOutputUtils`.
- Integration role: runs on the translation unit and performs its own AST traversal because default analyzer AST hooks skip template instantiations and lambdas.
- Risks: `isUnknownType` is pointer-pointee oriented and only cares about forward-declared C++ record pointees; template specialization definition discovery is partial and heuristic; system-header typedefs populate `SystemTypes` exemptions globally.
- Study notes: the checker tracks `DeclWithIssue` so emitted `BasicBugReport`s point back to the owning function/method context; Objective-C forward interfaces are treated as safe.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/MemoryUnsafeCastChecker.cpp`
- Purpose: AST matcher checker for explicit unsafe casts from base to derived or between unrelated pointer/reference-like object types.
- Important symbols: matcher binding names `BaseNode`, `DerivedNode`, `FromCastNode`, `ToCastNode`, `WarnRecordDecl`; `emitDiagnostics`, `emitDiagnosticsUnrelated`, custom matcher `mentionsBoundType`.
- Dependencies: AST matchers, `AnalysisDeclContext`, `BugReporter`, Clang AST type/cast matcher DSL.
- Integration role: scans each code body with matcher queries rather than path-sensitive analysis, emitting `BasicBugReport`s for explicit cast expressions.
- Risks: only explicit casts are matched; rule exclusions for `this` and template type parameters are matcher-based and may not cover all safe patterns; `mentionsBoundType` is defined here but not used in the visible logic.
- Study notes: there are separate matcher families for C++ pointer casts, ObjC object pointer casts, and desugared record/reference typedef cases, then parallel unrelated-type variants.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/NoDeleteChecker.cpp`
- Purpose: validates correct use of `[[clang::annotate_type("webkit.nodelete")]]` on functions by ensuring they cannot destruct objects through parameters or body behavior.
- Important symbols: `NoDeleteChecker`, `visitFunctionDecl`, `TrivialFunctionAnalysis TFA`, `isNoDeleteFunction`.
- Dependencies: `DynamicRecursiveASTVisitor`, `PtrTypesSemantics` for annotation lookup and triviality analysis, `DiagOutputUtils`.
- Integration role: translation-unit AST pass over function bodies. It reports either non-trivial parameters or non-trivial code inside annotated functions.
- Risks: correctness is delegated heavily to `TrivialFunctionAnalysis`; any under-approximation there weakens this checker. Dependent contexts are skipped entirely.
- Study notes: the first non-trivial parameter short-circuits body analysis; otherwise the first offending statement returned by `TFA.isTrivial(..., &OffendingStmt)` anchors the report range.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/PtrTypesSemantics.cpp`
- Purpose: core semantic library for WebKit smart-pointer/refcount/checked-pointer conventions plus “trivial function” analysis reused across many WebKit checkers.
- Important symbols: smart-pointer classifiers (`isRefType`, `isCheckedPtr`, `isRetainPtrOrOSPtr`, `isOwnerPtr`, `isSmartPtrClass`), capability queries (`isRefCountable`, `isCheckedPtrCapable`, `isUncounted`, `isUnchecked`), conversion/annotation helpers (`isCtorOfSafePtr`, `isPtrConversion`, `isNoDeleteFunction`), `RetainTypeChecker`, `TrivialFunctionAnalysisVisitor`.
- Dependencies: `ASTUtils`, Cocoa conventions, AST inheritance queries, a large `ConstStmtVisitor` implementation for triviality reasoning.
- Integration role: this is the semantic substrate for most WebKit checkers. It encodes naming conventions, annotation conventions, ownership-model heuristics, and recursive function-body analysis.
- Risks: many classifications are purely name-based or template-pattern based; annotations are read from attributed return types only; triviality analysis intentionally treats many side-effect-free patterns as safe and can be conservative or permissive depending on cache state and recursion handling.
- Study notes: `TrivialFunctionAnalysisVisitor` caches results on `Decl*`/`Stmt*` unions, handles recursion via `RecursiveFn`, and treats virtual calls, non-trivial destructors, and non-whitelisted calls as non-trivial. `RetainTypeChecker` learns bridged CF types from typedefs and redecls.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/PtrTypesSemantics.h`
- Purpose: public declarations for WebKit pointer semantics and triviality analysis.
- Important symbols: APIs for smart-pointer classification, ownership/checkedness queries, `RetainTypeChecker`, `TrivialFunctionAnalysis`, and conversion/annotation helpers.
- Dependencies: forward declarations only; implementation lives in `PtrTypesSemantics.cpp`.
- Integration role: the common contract consumed by all WebKit lifetime/style checkers in this directory subset.
- Risks: several APIs return `std::optional<bool>` to represent inconclusive analysis; callers must preserve that third state instead of collapsing it to false.
- Study notes: `TrivialFunctionAnalysis` exposes both declaration- and statement-level entry points while hiding the shared cache and visitor implementation.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/RawPtrRefCallArgsChecker.cpp`
- Purpose: framework plus three concrete checkers for unsafe raw pointer/reference arguments passed to calls and constructors: uncounted, unchecked, and unretained.
- Important symbols: abstract `RawPtrRefCallArgsChecker`, `visitCallOrConstructExpr`, `checkThisArg`, `checkArg`, `isPtrOriginSafe`, `shouldSkipCall`; concrete subclasses `UncountedCallArgsChecker`, `UncheckedCallArgsChecker`, `UnretainedCallArgsChecker`.
- Dependencies: `ASTUtils` pointer-origin tracing, `PtrTypesSemantics`, `RetainTypeChecker`, `TrivialFunctionAnalysis`, `EnsureFunctionAnalysis`, Cocoa conventions.
- Integration role: translation-unit AST traversal over calls, constructors, and ObjC messages. It validates actual arguments against parameter types and special-cases known-safe wrappers/transformations.
- Risks: skipping logic is extensive and heuristic, driven by function names, namespaces, triviality, and container methods; incorrect safelist entries directly change diagnostic behavior. Indirect calls rely on function prototype types when available.
- Study notes: `isPtrOriginSafe` delegates to `tryToFindPtrOrigin` with a callback that treats literals, safe-call-args, ensure-functions, and subclass-specific safe expressions/decls as acceptable origins.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/RawPtrRefLambdaCapturesChecker.cpp`
- Purpose: framework plus two concrete checkers for unsafe lambda captures of raw pointers/references: uncounted-or-unchecked and unretained.
- Important symbols: abstract `RawPtrRefLambdaCapturesChecker`, `visitLambdaExpr`, `reportBug`, `reportBugOnThisPtr`; concrete subclasses `UncountedLambdaCapturesChecker`, `UnretainedLambdaCapturesChecker`; complex `LocalVisitor` state such as `LambdasToIgnore`, `LambdaOwnerMap`, `ProtectedThisDecls`.
- Dependencies: `PtrTypesSemantics`, `ASTUtils`, `TrivialFunctionAnalysis`, optional `RetainTypeChecker`.
- Integration role: whole-TU AST pass that follows lambdas through direct uses, temporary wrappers, visitor/scope-exit helpers, and noescape parameter annotations before deciding whether capture diagnostics are needed.
- Risks: many WebKit-/STL-specific escape exemptions are name-based (`makeScopeExit`, `makeVisitor`, `WTF::switchOn`, `std::ranges`, etc.); “protected this” logic is intricate and may be fragile for new wrapper forms.
- Study notes: trivial lambda bodies are skipped entirely; explicit vs implicit capture wording is preserved in diagnostics; `this` capture checking depends on the enclosing method/ObjC self type tracked in `ClsType`.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/RawPtrRefLocalVarsChecker.cpp`
- Purpose: framework plus three concrete checkers that flag unsafe local/global/static raw pointer/reference variables and assignments unless their origins are provably backed by safe owners/guards.
- Important symbols: abstract `RawPtrRefLocalVarsChecker`, `visitVarDecl`, `shouldSkipVarDecl`, `reportBug`; guard-analysis helpers `GuardianVisitor`, `isGuardedScopeEmbeddedInGuardianScope`, `isRefcountedStringsHack`; concrete subclasses for uncounted/unchecked/unretained.
- Dependencies: `ASTUtils`, `EnsureFunctionAnalysis`, `PtrTypesSemantics`, optional `RetainTypeChecker`, `DynamicRecursiveASTVisitor`.
- Integration role: scans declarations and assignment LHSs, but prunes traversal through trivial control-flow regions using `TrivialFunctionAnalysis` to focus on meaningful scopes.
- Risks: guardian inference is scope- and mutation-based, not alias-aware; the string hack is explicitly ad hoc; origin safety relies on callback heuristics shared with other WebKit checkers.
- Study notes: parameters are treated specially in reports (“assignment to parameter”); safe origins include `this`, `nullptr`, integers, const owner members, ensure-functions, guarded locals, and parameters.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/RawPtrRefMemberChecker.cpp`
- Purpose: framework plus three concrete checkers that ban raw pointer/reference members, ivars, and properties to unsafe pointee categories: ref-countable, CheckedPtr-capable, or retainable.
- Important symbols: abstract `RawPtrRefMemberChecker`, `visitRecordDecl`, `visitMember`, `visitObjCDecl`, `visitIvarDecl`, `visitObjCPropertyDecl`, `visitPropImpl`, `isPropImplUnsafePtr`, `reportBug`; concrete subclasses `NoUncountedMemberChecker`, `NoUncheckedPtrMemberChecker`, `NoUnretainedMemberChecker`.
- Dependencies: `PtrTypesSemantics`, optional `RetainTypeChecker`, ObjC AST classes, `DiagOutputUtils`.
- Integration role: TU-wide structural checker over C++ record fields and Objective-C properties/ivars, with property-synthesis handling to avoid duplicate reports.
- Risks: safety policy is mostly type-based and can unwrap nested pointer layers until an unsafe pointee is found; ObjC property handling treats `assign` specially and relies on ARC/default-synthesis state from `RetainTypeChecker`.
- Study notes: smart-pointer classes themselves are skipped wholesale; for unretained checks, typedef-wrapped retainable types can change how the diagnostic prints via `printPointer`.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/RefCntblBaseVirtualDtorChecker.cpp`
- Purpose: flags publicly inherited reference-countable base classes that lack virtual destructors when used as polymorphic bases in WebKit-style refcount hierarchies.
- Important symbols: `RefCntblBaseVirtualDtorChecker`, `DerefFuncDeleteExprVisitor`, `isClassWithSpecializedDelete`, `reportBug`.
- Dependencies: AST inheritance queries, `ASTUtils`, `PtrTypesSemantics`, custom statement visitor over `deref` bodies to detect specialized delete patterns.
- Integration role: TU-wide class analysis that first collects CRTP/exemption information, then inspects each user-defined class’s public bases for `ref`/`deref` semantics and destructor requirements.
- Risks: specialized-delete detection is heuristic and body-dependent; inconclusive template instantiations return `std::nullopt` and suppress reporting; only public/struct-default-public inheritance paths are considered.
- Study notes: bases named `WTF::NoVirtualDestructorBase` are exempt; CRTP-style bases are filtered out during the initial traversal; a base with a `deref` implementation that deletes the derived specialization is also exempted.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/RetainPtrCtorAdoptChecker.cpp`
- Purpose: enforces correct ownership-transfer usage around `RetainPtr`, `adoptNS`/`adoptCF`/OS-object adopters, create/copy APIs, and ARC-sensitive retain semantics.
- Important symbols: `RetainPtrCtorAdoptChecker`, `RetainSummaryManager Summaries`, `CreateOrCopyOutArguments`, `CreateOrCopyFnCall`, `checkAdoptCall`, `checkCreateOrCopyFunction`, `checkBridgingRelease`, `isOwned`, `reportUseAfterFree`, `reportLeak`.
- Dependencies: Cocoa conventions, `RetainSummaryManager`, `RetainTypeChecker`, `ASTUtils::isAllocInit`, `PtrTypesSemantics`.
- Integration role: TU-wide AST pass tracking which expressions already represent +1 results or out-parameters, then reporting when adoption consumes +0 values or when +1 values leak via direct use or `RetainPtr` construction.
- Risks: ownership classification is intentionally heuristic and expression-driven; many paths are name-based (`Create`/`Copy`, adopt function names, cast helpers); state is stored in mutable sets during a single checker run, so traversal order matters for duplicate suppression.
- Study notes: under ARC, some patterns are accepted or conditionally diagnosed differently; create/copy returns are tracked both from summary effects and simple substring matching on function names.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/Yaml.h`
- Purpose: helper template for loading checker/package configuration from YAML files.
- Important symbols: `getConfiguration<T, Checker>`.
- Dependencies: `CheckerManager`, `SourceManager`/`FileManager`/`VirtualFileSystem`, `llvm::yaml::Input`, `std::optional`.
- Integration role: one reusable path from checker option string to parsed config object, including user-facing option validation diagnostics.
- Risks: requires `T` to have LLVM YAML `MappingTraits`; empty path silently returns `nullopt`; YAML parse errors are reported as invalid checker option values, not hard failures.
- Study notes: file contents are read through Clang’s VFS, so overlays and virtual files participate naturally.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/cert/InvalidPtrChecker.cpp`
- Purpose: CERT checker for use of pointers invalidated by environment-modifying functions or by APIs whose previous returned buffer becomes invalid after a subsequent call.
- Important symbols: `InvalidPtrChecker`, state traits `InvalidMemoryRegions`, `MainEnvPtrRegion`, `GetenvEnvPtrRegions`, `PreviousCallResultMap`; handler maps `EnvpInvalidatingFunctions` and `PreviousCallInvalidatingFunctions`; `findInvalidatedSymbolicBase`.
- Dependencies: path-sensitive callbacks `Location`, `BeginFunction`, `PostCall`; `CallDescriptionMap`; note tags and bug reports.
- Integration role: seeds `main`’s `envp`, tracks `getenv` results, invalidates them after functions like `setenv`/`putenv`, and also tracks “previous return buffer invalidated by next call” APIs such as `strerror` and `setlocale`.
- Risks: invalidation tracking is region/symbolic-base based and intentionally conservative; optional pedantic mode `InvalidatingGetEnv` changes semantics; only non-inlined calls are checked for invalidated-argument usage.
- Study notes: diagnostics use note tags to highlight the last invalidation point and avoid duplicate earlier notes by clearing prior interestingness markers.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/APSIntType.cpp`
- Purpose: implements range-fit testing for analyzer integer abstractions.
- Important symbols: `APSIntType::testInRange`, enum-like return values `RTR_Below`, `RTR_Within`, `RTR_Above`.
- Dependencies: `llvm::APSInt`; type state `IsUnsigned` and `BitWidth` from `APSIntType`.
- Integration role: foundational numeric utility used by symbolic evaluation/conversion logic to judge whether concrete integer values fit target analyzer integer types.
- Risks: behavior depends on `AllowSignConversions`, and the signed/unsigned bit computations are subtle; negative signed-to-unsigned handling is explicitly special-cased.
- Study notes: when sign conversions are disallowed, the minimum-bit calculation intentionally models C-style conversion constraints rather than just raw active/significant bit counts.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/AnalysisManager.cpp`
- Purpose: constructs and owns core analysis infrastructure, especially `AnalysisDeclContextManager` and diagnostic consumers.
- Important symbols: `AnalysisManager::AnalysisManager`, `anchor`, `FlushDiagnostics`, destructor.
- Dependencies: `ASTContext`, `Preprocessor`, `CheckerManager`, `AnalyzerOptions`, CFG build options, optional `CodeInjector`.
- Integration role: central setup point for CFG construction policy. Constructor wires many analyzer options into `AnaCtxMgr`, then force-enables “always add” CFG elements while tweaking a few selective flags.
- Risks: option interactions matter; constructor unconditionally calls `setAllAlwaysAdd()` and then overrides specific fields, so downstream behavior depends on this layering.
- Study notes: loop-exit CFG elements are enabled whenever loop unrolling is enabled; destructor simply flushes path diagnostics through all registered consumers.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/AnalyzerOptions.cpp`
- Purpose: implements option parsing/access helpers for analyzer-wide and checker-specific string-backed configuration.
- Important symbols: `printFormattedEntry`, `getExplorationStrategy`, `getCTUPhase1Inlining`, `getIPAMode`, `mayInlineCXXMemberFunction`, `getCheckerStringOption`, `getCheckerBooleanOption`, `getCheckerIntegerOption`.
- Dependencies: LLVM `StringSwitch`, `formatted_raw_ostream`, `Twine`, `assert`, analyzer config table.
- Integration role: converts stored string config into typed enums/bools/ints and resolves checker option lookup through dotted parent namespaces.
- Risks: invalid values are enforced by `assert`/`llvm_unreachable`, so validation is expected to have happened earlier in registry/config processing; parent-option search trims checker names by `.` components.
- Study notes: `printFormattedEntry` does simple word wrapping by splitting on spaces once the formatted stream column exceeds `MinLineWidth`.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/BasicValueFactory.cpp`
- Purpose: allocator/interning layer for persistent analyzer values: `APSInt`s, `CompoundValData`, lazy compound values, pointer-to-member descriptors, and persistent `SVal` tuples.
- Important symbols: `CompoundValData::Profile`, `LazyCompoundValData::Profile`, `PointerToMemberData::Profile`, `BasicValueFactory::~BasicValueFactory`, `getValue`, `getCompoundValData`, `getLazyCompoundValData`, `getPointerToMemberData`, `accumCXXBase`, `evalAPSInt`, `getPersistentSValWithData`, `getPersistentSValPair`.
- Dependencies: LLVM folding sets and immutable lists, analyzer `SVal`/`StoreRef`/region types, AST cast path info for member-pointer adjustments.
- Integration role: low-level canonicalization service used throughout path-sensitive analysis so equal abstract values share storage and identity.
- Risks: manual destructor cleanup is necessary because arena-allocated `APSInt` nodes never get normal destruction; member-pointer cast accumulation has a FIXME for reinterpret-cast correctness; arithmetic helpers return `nullopt` on UB-like cases such as divide-by-zero or oversized shifts.
- Study notes: `accumCXXBase` treats `CK_DerivedToBaseMemberPointer` as removal of matching base-specifier path components and asserts the stored base list has no repeated elements; persistent `SVal` containers are lazily allocated.
