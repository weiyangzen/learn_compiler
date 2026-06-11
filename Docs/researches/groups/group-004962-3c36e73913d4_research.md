## `sources/llvm-project/clang/lib/Sema/JumpDiagnostics.cpp`

- Purpose: implements `JumpScopeChecker`, the semantic pass that rejects or warns on jumps entering or leaving protected scopes where initialization, destruction, EH cleanup, or structured-region rules would be violated.
- Core data model:
  - `GotoScope` encodes a synthetic scope tree separate from lexical `Scope`, with `ParentScope`, entry diagnostic (`InDiag`), exit diagnostic (`OutDiag`), and source `Loc`.
  - `Scopes` stores the synthetic tree; `LabelAndGotoScopes` maps labels/jumps/statements to scope IDs; `Jumps`, `IndirectJumps`, `IndirectJumpTargets`, and `MustTailStmts` collect deferred checks.
- Important logic:
  - `BuildScopeInformation(...)` walks AST nodes and declarations, creating protected scopes for VLA declarations, cleanups, destructors, ObjC lifetime vars, `if constexpr` / `if consteval`, ObjC/SEH/C++ try regions, statement expressions, OpenMP/OpenACC structured blocks, `defer`, block captures, lifetime-extended temporaries, etc.
  - `GetDiagForGotoScopeDecl` is the key policy function for local declarations; it decides whether a decl creates jump protection and which diagnostics apply.
  - `GetDeepestCommonScope` supports jump analysis by finding the scope LCA.
- Verification passes:
  - `VerifyJumps()` handles direct `goto`, `switch` case-entry, constant-target indirect gotos, and `asm goto`.
  - `VerifyIndirectJumps()` treats indirect/asm jumps more strictly because unknown targets prevent ordered cleanup; it computes trivial reachability with `llvm::BitVector`.
  - `VerifyMustTailStmts()` forbids `[[clang::musttail]]` returns from scopes needing cleanups.
- Diagnostics behavior is language- and mode-sensitive:
  - Microsoft compatibility downgrades some errors to warnings.
  - C++98 / C++ compatibility warnings are split out via `IsCXX98CompatWarning` / `IsCppCompatWarning`.
  - `CHECK_PERMISSIVE` lets the pass tolerate incomplete scope maps after unrecoverable parsing/sema errors.
- Dependencies visible here: broad AST statement/decl classes, `Sema`, AMDGPU predicate checks, ObjC/OpenMP/OpenACC statement nodes, and Clang diagnostic IDs.
- Integration role: called via `Sema::DiagnoseInvalidJumps(Stmt *Body)` after a function body is available; this is the central semantic enforcement point for branch-scope validity.
- Risks:
  - Highly policy-dense and feature-coupled; adding a new statement kind with cleanup or structured control semantics requires updating this walker.
  - Correctness depends on matching every relevant AST form in `BuildScopeInformation`; omissions can silently allow invalid control flow.
  - Diagnostics are subtle because “enter” and “exit” protection differ for direct vs indirect jumps.

## `sources/llvm-project/clang/lib/Sema/MultiplexExternalSemaSource.cpp`

- Purpose: implements a fan-out/fan-in adapter over multiple `ExternalSemaSource` instances, so Sema/AST queries can be serviced by several backing sources.
- Core symbol: `MultiplexExternalSemaSource::Sources`, populated by the two-source constructor and `AddSource`.
- Dispatch patterns:
  - First-hit lookup for singular objects: `GetExternalDecl`, `GetExternalSelector`, `GetExternalDeclStmt`, `GetExternalCXXBaseSpecifiers`, `GetExternalCXXCtorInitializers`, `getModule`, `CorrectTypo`, `MaybeDiagnoseMissingCompleteType`, `layoutRecordType`.
  - Broadcast to all sources for side effects or cache completion: `CompleteRedeclChain`, `CompleteType`, `ReadComments`, `StartedDeserializing`, `InitializeSema`, `ForgetSema`, `AssignedLambdaNumbering`, etc.
  - Aggregate/append behavior for collections: `FindExternalVisibleDeclsByName`, `LoadExternalSpecializations`, lexical/file-region decl reads, namespace/selector/vtable/template queues, weak identifiers, late-parsed templates, and similar.
- Important semantics:
  - `hasExternalDefinitions` returns the first non-hazy answer, otherwise `EK_ReplyHazy`.
  - `LookupUnqualified` lets every source mutate the same `LookupResult`, then reports `!R.empty()`.
  - `GetNumExternalSelectors` sums counts across sources.
- Dependencies visible here: `ExternalASTSource` / `ExternalSemaSource` APIs, `LookupResult`, `Scope`, AST declaration classes, and `llvm::IntrusiveRefCntPtr`.
- Integration role: this is infrastructure glue for composing AST readers, indexes, or plugin-provided sema sources without rewriting callers to handle multiple backends.
- Risks:
  - Result order is source-order dependent; first source wins for singular queries.
  - Aggregating methods can accumulate duplicates if underlying sources overlap.
  - Broadcast methods assume side effects are safe and idempotent across sources; conflicting implementations could be hard to debug.
- Study note: most methods are intentionally thin wrappers; the interesting behavior is the chosen merge policy per API shape.

## `sources/llvm-project/clang/lib/Sema/OpenCLBuiltins.td`

- Purpose: TableGen source for OpenCL builtin declarations used when Clang resolves unresolved OpenCL function names under `-fdeclare-opencl-builtins`.
- Core configuration classes:
  - `Version`, `AddressSpace`, `FunctionExtension`, `TypeExtension`.
  - `QualType`, `Type`, and derived type constructors: `VectorType`, `PointerType`, `ConstType`, `VolatileType`, `ImageType`, `EnumType`, `TypedefType`.
  - `TypeList`, `IntList`, `GenericType` for overload families.
  - `Builtin` plus attribute tuple `Attr` (`Pure`, `Const`, `Convergent`).
- Important modeling details:
  - `ImageType` injects extra type-extension requirements for writable `image3d_t`, read-write images, and depth-image builtins.
  - `concatExtension` composes extension requirements for generated variants.
  - `GenericType` expresses OpenCL “gentype” families and vector-width cartesian products.
- Visible builtin coverage is extensive:
  - Scalar/vector conversions, work-item queries, math/common/geometric/relational builtins.
  - Address-space-sensitive pointer builtins (`MathWithPointer`, `VloadVstore`, `VloadVstoreHalf`).
  - Synchronization, async copy/prefetch, atomics (legacy and OpenCL 2.0 explicit variants), image read/write/query APIs, work-group functions, device enqueue, subgroup APIs, Intel subgroup extensions, ARM dot-product, AMD media ops.
- Dependencies/integration:
  - Comments reference an emitter/backend that turns these records into builtin declarations; `QualType.TypeExpr` strings are evaluated in that generation path.
  - The file depends on Clang address-space enums (`clang::LangAS::*`) and helper hooks like `getOpenCLEnumType(...)` / `getOpenCLTypedefType(...)`.
- ABI/tooling relevance:
  - This file is effectively the declarative ABI surface for OpenCL builtin overloads, type qualifiers, address spaces, version gating, and extension gating.
  - Wrong entries here change overload resolution and generated builtin availability without touching C++ Sema code.
- Risks:
  - Combinatorial generation is large; small template changes can affect many overloads.
  - Address-space or extension-gating mistakes are easy to introduce and hard to spot manually.
  - The file documents emitter limitations explicitly, e.g. some spec “gentype” forms and enum-handling gaps are approximated rather than modeled exactly.
- Study note: start with the type system classes and `Builtin` schema, then inspect multiclasses (`MathWithPointer`, `VloadVstore`, `BuiltinAtomicExplicit`, `OpenCL2Atomics`) because they explain most of the file’s structure.

## `sources/llvm-project/clang/lib/Sema/ParsedAttr.cpp`

- Purpose: implements parsed-attribute allocation, metadata lookup, argument-count checking, and a few appurtenance/compatibility helpers around `ParsedAttr`.
- Memory management:
  - `ParsedAttr::allocated_size()` computes exact storage size for variant payload layouts (`Availability`, `TypeTagForDatatype`, `Property`, parsed type, or argument array).
  - `AttributeFactory` uses size-segregated freelists (`FreeLists`) plus bump allocation (`Alloc`) for fast churn during parsing.
  - `deallocate` optionally `memset`s reclaimed storage in debug builds.
- Pool mechanics:
  - `AttributePool::takePool` and `takeFrom` move ownership of parsed attributes between containers.
  - `reclaimPool` returns all pooled attrs to the factory freelists.
- Metadata/dispatch:
  - `#include "clang/Sema/AttrParsedAttrImpl.inc"` injects generated builtin attribute metadata.
  - `ParsedAttrInfo::get` resolves metadata by parsed kind first, then handles ignored attrs, then searches plugin-provided attribute implementations by normalized full name and syntax.
  - `getAllBuiltin()` exposes the builtin attr info table.
- Semantic helpers exposed here:
  - Accessors for min/max args, arg members, custom parsing, target specificity, stmt/type-attr classification, GCC knowledge, pragma support, expr-pack acceptance, semantic spelling, variadic-arg heuristic.
  - `diagnoseAppertainsTo`, `diagnoseMutualExclusion`, `diagnoseLangOpts`, `handleAttrWithDelayedArgs` forward into `ParsedAttrInfo`.
- Notable policy:
  - `slidesFromDeclToDeclSpecLegacyBehavior()` hardcodes a small list of standard-syntax type attrs allowed to “slide” for historical compatibility; comments explicitly say this list should shrink, not grow.
  - `hasVariadicArg()` uses `OptArgs == 15` as a sentinel heuristic rather than explicit storage.
- Dependencies visible here: AST context/identifiers/target info, `Sema`, generated attribute metadata, and plugin attribute registration.
- Integration role: this file sits between parsing and semantic attribute handling; it provides storage discipline plus attr-table-based behavior lookup used across Sema.
- Risks:
  - Free-list indexing assumes size/alignment invariants; any layout change must preserve them.
  - The plugin lookup path depends on spelling normalization and syntax rewriting (`ContextSensitiveKeyword` -> `Keyword`).
  - Sentinel-based variadic detection is compact but brittle if attribute schema limits change.

## `sources/llvm-project/clang/lib/Sema/Scope.cpp`

- Purpose: implements `Scope`, Clang’s lexical-scope record used during parsing/sema for control-flow context, declaration visibility, mangling numbering, and NRVO tracking.
- Central routine: `Scope::setFlags(Scope *parent, unsigned flags)`.
  - Initializes parent links (`AnyParent`, `FnParent`, `BlockParent`, `TemplateParamParent`, `DeclParent`).
  - Propagates or clears control-flow parents (`BreakParent`, `ContinueParent`) depending on whether a nested function scope is entered.
  - Updates depth/prototype depth and OpenMP-related inherited flags.
  - Maintains Microsoft mangling counters for declaration-containing scopes.
- Other lifecycle methods:
  - `Init` resets mutable per-scope state (`DeclsInScope`, `UsingDirectives`, `Entity`, `ErrorTrap`, labels, `NRVO`).
  - `containedInPrototypeScope` walks parents to test prototype nesting.
  - `EnterLoopBody`, `EnterSwitchBody`, `LeaveLoopBody` mutate break/continue semantics dynamically for compound loop/switch bodies.
- NRVO handling:
  - `updateNRVOCandidate` clears competing return slots in this and enclosing scopes until an entity boundary, then records whether `VD` can still occupy a return slot.
  - `applyNRVO` marks the candidate variable and propagates candidate/null-state upward when the current scope is not an entity boundary.
- Debugging support:
  - `dump` / `dumpImpl` print scope flags, parent, depth, mangling numbers, entity, and NRVO state.
  - `dumpImpl` includes the visible flag-to-name mapping for many scope kinds, including OpenMP/OpenACC/SEH/lambda/friend/type-alias flags.
- Dependencies visible here: `clang::Decl`, `llvm::raw_ostream`, and `Scope` flag definitions from the header.
- Integration role: `Scope` is parser/sema runtime state, distinct from AST scopes; it drives control-statement validity, name lookup context, and ABI-relevant MS mangling numbering.
- Risks:
  - `setFlags` is high-impact and stateful; incorrect propagation of parents or flags can break unrelated behaviors.
  - NRVO logic is subtle because it propagates both a candidate and an explicit “not allowed” state.
  - The dump flag table is manual and easy to let drift from enum definitions.

## `sources/llvm-project/clang/lib/Sema/ScopeInfo.cpp`

- Purpose: implements `FunctionScopeInfo` and related semantic-context helpers that accumulate per-function/block/lambda analysis state during Sema.
- `FunctionScopeInfo::Clear()` is the reset point for a large amount of per-body state:
  - control-flow markers (`HasBranchProtectedScope`, `HasIndirectGoto`, `HasFallthroughStmt`, etc.),
  - ObjC initializer/super-call diagnostics state,
  - first-location tracking for returns/tries/VLAs/coroutines,
  - coroutine bookkeeping (`CoroutinePromise`, suspend pointers, parameter moves),
  - collections such as `SwitchStack`, `Returns`, `WeakObjectUses`, `Blocks`, `ByrefBlockVars`, `AddrLabels`.
- Weak-reference tracking:
  - `WeakObjectProfileTy::getBaseInfo` canonicalizes a base object from several AST forms (`DeclRefExpr`, `MemberExpr`, `ObjCIvarRefExpr`, `PseudoObjectExpr`) and notes whether the base is “exact” (`this`, `self`, direct var, etc.).
  - Constructors for `WeakObjectProfileTy` normalize ObjC property refs, ivars, decl refs, and message/property access.
  - `recordUseOfWeak` records reads/messages keyed by normalized weak object identity.
  - `markSafeWeakUse` recursively descends through wrapper expressions and marks the most recent matching weak read as safe.
- Capture helpers:
  - `Capture::isInitCapture()` distinguishes direct lambda init-captures from nested re-captures.
  - `CapturingScopeInfo::isVLATypeCaptured()` scans capture records for a specific `VariableArrayType`.
  - `LambdaScopeInfo::visitPotentialCaptures()` enumerates deferred capture candidates from `DeclRefExpr`, `MemberExpr`, and `FunctionParmPackExpr`.
  - `lambdaCaptureShouldBeConst()` derives implicit capture constness from explicit object parameter constness or lambda mutability.
- Dependencies visible here: AST decl/expr nodes, ObjC expressions/properties/messages, C++ lambda/coroutine expressions, and `sema` namespace scope-info classes.
- Integration role: this is bookkeeping infrastructure used while semantically analyzing bodies; later diagnostics and AST construction consult this accumulated state.
- Risks:
  - Weak-use profiling depends on matching a limited set of AST node shapes; new wrappers or expression forms can evade canonicalization.
  - `markSafeWeakUse` is order-sensitive because it marks the most recent matching read.
  - `Clear()` must stay synchronized with any newly added `FunctionScopeInfo` fields or stale state will leak across body analyses.
