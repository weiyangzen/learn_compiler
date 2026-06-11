## `sources/llvm-project/clang/include/clang/Sema/Overload.h`
Purpose: central Sema-side model for C++ overload resolution, implicit conversion ranking, overload candidate storage, and deferred template candidate handling.

- Important symbols: `OverloadingResult`, `ImplicitConversionKind`, `ImplicitConversionRank`, `NarrowingKind`, `StandardConversionSequence`, `UserDefinedConversionSequence`, `ImplicitConversionSequence`, `OverloadCandidate`, `OverloadCandidateSet`, and `isBetterOverloadCandidate`.
- Configuration/encoding details: many enums are intentionally rank-ordered so smaller values mean “better”; `OverloadCandidateRewriteKind` is both bitflag and preference rank; several structs use bitfields and opaque `QualType` pointers for size/perf; `OverloadCandidateSet` has inline storage plus `BumpPtrAllocator` fallback.
- Dependencies: tightly coupled to AST decl/type/expr nodes, template deduction (`TemplateDeduction.h`), diagnostics/fix-its, `Sema`, LLVM containers/allocator utilities, and language-mode concepts like CUDA, OpenCL, HLSL, Objective-C ARC, and C++20 operator rewriting.
- Integration role: this header is effectively the semantic contract between overload-building code and overload-comparison/diagnostic code. It models viable/bad/ambiguous conversions, tracks final conversion for conversion operators, and supports deferred template deduction for code completion and performance-sensitive paths.
- Risks: union + manual lifetime management (`ImplicitConversionSequence`, `AmbiguousConversionSequence`) is correctness-sensitive; bitfield packing and opaque-pointer storage make invariant violations hard to debug; deferred candidate intrusive list and inline allocator require matching destruction logic; many language-specific conversion kinds increase risk of comparator/regression bugs.
- Study notes: start with `StandardConversionSequence::isPerfect`, `ImplicitConversionSequence::getKindRank`, `OverloadCandidate::isPerfectMatch`, `OverloadCandidateSet::BestViableFunction`, and `OperatorRewriteInfo`; these show how ranking, rewritten operators, and deferred candidates fit together.

## `sources/llvm-project/clang/include/clang/Sema/Ownership.h`
Purpose: lightweight parser/Sema ownership bridge for opaque semantic pointers and tri-state parse results (`usable` / `unset` / `invalid`).

- Important symbols: `OpaquePtr`, `UnionOpaquePtr`, `ActionResult`, `ParsedType`, `ExprResult`, `StmtResult`, `TypeResult`, `DeclResult`, and helper constructors like `ExprError()` / `StmtEmpty()`.
- Configuration/encoding details: `ActionResult` has a generic form plus a compressed specialization using low pointer bits when `IsResultPtrLowBitFree` is true; specializations are provided for `Expr*`, `Stmt*`, `CXXBaseSpecifier*`, and `CXXCtorInitializer*`.
- Dependencies: AST parser-facing types (`Expr`, `Stmt`, `Decl`, `QualType`, `TemplateName`, `TemplateParameterList`), LLVM pointer traits, and diagnostics builders.
- Integration role: lets the parser traffic in semantic objects without requiring full type knowledge, and gives parse actions a standard error propagation mechanism that avoids exceptions and distinguishes absent nodes from invalid ones.
- Risks: correctness depends on pointer-alignment assumptions for compressed `ActionResult`; `OpaquePtr` intentionally erases type information, so misuse is easy if callers mix pointer categories.
- Study notes: understand this before reading `ParsedAttr.h` and `ParsedTemplate.h`; those headers rely on `ParsedType`, `ParsedTemplateTy`, and `ActionResult` idioms heavily.

## `sources/llvm-project/clang/include/clang/Sema/ParsedAttr.h`
Purpose: parsed-attribute storage layer for Sema, including attribute arguments, special-case payloads, allocation pools, and attribute list manipulation.

- Important symbols: `ParsedAttr`, `AvailabilityChange`, `ArgsUnion`, `AttributeFactory`, `AttributePool`, `ParsedAttributesView`, `ParsedAttributes`, and enums `AttributeArgumentNType` / `AttributeDeclKind`.
- Configuration/encoding details: `ParsedAttr` inherits `AttributeCommonInfo` and uses `llvm::TrailingObjects` to inline heterogeneous payloads: argument unions, availability data, type-tag data, parsed type payload, and property payload. Several booleans cache semantic state such as `Invalid`, `UsedAsTypeAttr`, `HasProcessingCache`, and `IsPragmaClangAttribute`.
- Dependencies: attribute metadata (`ParsedAttrInfo`, `AttrSubjectMatchRules`, `AttributeCommonInfo`), parser ownership types (`ParsedType`), source locations, diagnostics, and LLVM allocator/container utilities.
- Integration role: parser populates `ParsedAttributes`; later Sema queries arity, appertains-to rules, language/target availability, semantic spelling, OpenCL/SYCL/HLSL address-space mapping, and delayed-argument handling. `AttributeFactory`/`AttributePool` amortize many short-lived allocations during parsing.
- Risks: object lifetime is custom and nonstandard (`~ParsedAttr()` and `operator delete` deleted); trailing-object exclusivity rules must stay consistent with constructors and `allocated_size`; cached processing state is mutable and can become stale if invariants change.
- Study notes: focus on constructor variants and pool `create*` methods first, then on query helpers like `checkExactlyNumArgs`, `diagnoseAppertainsTo`, and `asOpenCLLangAS` to see how syntax storage feeds semantic validation.

## `sources/llvm-project/clang/include/clang/Sema/ParsedTemplate.h`
Purpose: parser-side representation of template arguments and annotated template-id tokens before full semantic lowering.

- Important symbols: `ParsedTemplateArgument`, `TemplateIdAnnotation`, and `getTemplateParamsRange`.
- Configuration/encoding details: `ParsedTemplateArgument` stores one of type / non-type / template argument in a raw `void*`, with optional scope specifier and ellipsis location for template-template pack expansions. `TemplateIdAnnotation` uses `TrailingObjects<ParsedTemplateArgument>` and manual allocation via `llvm::safe_malloc`.
- Dependencies: template kinds, operator kinds, source locations, `DeclSpec` (`CXXScopeSpec`), and ownership wrappers (`ParsedType`, `ParsedTemplateTy`).
- Integration role: this is the parser’s compact handoff object for template-id tokens and constrained-template syntax, bundling spelling locations, template identity, argument pack, and “best-effort invalid” state.
- Risks: manual `Create`/`Destroy` ownership with placement new and `free()` is fragile; invalid-name and invalid-args are tracked separately, so callers must check both; raw `void*` payloads again rely on strict kind discipline.
- Study notes: `TemplateIdAnnotation::Create`, `Destroy`, `mightBeType`, and `ParsedTemplateArgument` accessors are the key entry points. This header is mostly about transient parse-time representation, not template semantics.

## `sources/llvm-project/clang/include/clang/Sema/RISCVIntrinsicManager.h`
Purpose: abstract interface for Sema support that lazily creates RISC-V intrinsic declarations during lookup.

- Important symbols: `sema::RISCVIntrinsicManager`, `IntrinsicKind`, `InitIntrinsicList()`, and `CreateIntrinsicIfFound(...)`.
- Configuration/encoding details: the supported categories are enumerated as `RVV`, `SIFIVE_VECTOR`, and `ANDES_VECTOR`; the interface is intentionally minimal and purely virtual.
- Dependencies: `LookupResult`, `IdentifierInfo`, and `Preprocessor`.
- Integration role: allows target-specific intrinsic managers to hook identifier lookup, populate symbol tables, and expose vector intrinsic APIs without baking concrete target logic into generic Sema declarations.
- Risks: interface does not expose ownership/lifetime or threading guarantees; concrete implementations must ensure lookup-time creation is deterministic and consistent with preprocessor/target state.
- Study notes: this file is just the contract. Real behavior lives in implementation classes elsewhere.

## `sources/llvm-project/clang/include/clang/Sema/Redeclaration.h`
Purpose: tiny policy enum describing how lookup should behave when the caller intends redeclaration rather than ordinary name reference.

- Important symbols: `RedeclarationKind` with `NotForRedeclaration`, `ForVisibleRedeclaration`, and `ForExternalRedeclaration`.
- Configuration/encoding details: `ForExternalRedeclaration` explicitly permits finding non-visible external-linkage declarations in addition to visible ones.
- Dependencies: none beyond the enum itself; notably this header is not wrapped in `namespace clang`.
- Integration role: provides a compact mode bit for lookup/redeclaration code paths to distinguish reference lookup from visible-only redeclaration lookup and external-linkage redeclaration lookup.
- Risks: namespace-less declaration increases collision sensitivity if included broadly; semantics are concise here, so correctness depends on consistent interpretation by lookup code elsewhere.
- Study notes: treat this as a cross-cutting lookup policy token, not as a behavior implementation.

## `sources/llvm-project/clang/include/clang/Sema/Scope.h`
Purpose: transient parser scope model used for declaration visibility, control-flow properties, scope ancestry shortcuts, NRVO tracking, and MSVC mangling counters.

- Important symbols: `Scope`, `ScopeFlags`, `AddDecl`, `EnterLoopBody`, `EnterSwitchBody`, `containedInPrototypeScope`, `updateNRVOCandidate`, and `applyNRVO`.
- Configuration/encoding details: scope properties are bitflags with many language/extension modes (`OpenMP`, `OpenACC`, Objective-C, SEH, lambda, friend, type alias, class inheritance). The object caches direct links to important ancestors (`FnParent`, `BreakParent`, `ContinueParent`, `BlockParent`, `TemplateParamParent`, `DeclParent`) for fast semantic queries.
- Dependencies: AST decl/context nodes, diagnostics (`DiagnosticErrorTrap`), LLVM small containers, and `std::optional` for NRVO state.
- Integration role: parser pushes/pops `Scope` objects while parsing, and Sema uses them to answer “where am I?” questions: declaration containment, branch legality, lookup continuation, prototype depth, using-directives, and return-slot / NRVO eligibility.
- Risks: many invariants are encoded implicitly by `setFlags` and `Init`; stale parent shortcuts or wrong flags can cause subtle lookup/control-flow bugs; `NRVO` uses a tri-state optional+pointer encoding that requires careful interpretation.
- Study notes: read `ScopeFlags` first, then the ancestor-pointer fields, then `AddDecl`/NRVO methods. The class is optimized around fast queries during parse, not ownership of AST nodes.

## `sources/llvm-project/clang/include/clang/Sema/ScopeInfo.h`
Purpose: semantic per-function/per-capturing-context state for bodies being parsed, including branches, returns, coroutine state, captures, weak-object diagnostics, and lambda/block/captured-region metadata.

- Important symbols: `sema::FunctionScopeInfo`, `CompoundScopeInfo`, `PossiblyUnreachableDiag`, `Capture`, `CapturingScopeInfo`, `BlockScopeInfo`, `CapturedRegionScopeInfo`, and `LambdaScopeInfo`.
- Configuration/encoding details: `FunctionScopeInfo` uses a compact bitfield-heavy layout for branch/coroutine/ObjC/OpenMP state; capture handling distinguishes by-copy, by-ref, block, VLA, and `this`; lambda state tracks explicit captures, generic-lambda template params, potential captures, and non-ODR-use bookkeeping.
- Dependencies: AST expr/type nodes, captured-stmt support, cleanup info, diagnostics, `DeclSpec`, many LLVM containers, and ObjC/C++/coroutine-specific declarations.
- Integration role: this is the main mutable semantic context while parsing bodies. It accumulates returns for NRVO/type deduction, switch stacks, blocks/byref vars, delayed diagnostics, weak-object uses, coroutine suspend data, and capture lists for blocks/lambdas/OpenMP-style captured regions.
- Risks: very stateful and language-feature-dense; many booleans and side tables must stay synchronized with parser/Sema actions. Weak-object profiling uses custom identity heuristics, so precision is intentionally approximate. Capture bookkeeping for generic lambdas and potentially-evaluated-if-used contexts is subtle and ABI-sensitive.
- Study notes: start with `FunctionScopeInfo` flags and collections, then `Capture`/`CapturingScopeInfo`, then `LambdaScopeInfo` methods like `addPotentialCapture`, `markVariableExprAsNonODRUsed`, and `visitPotentialCaptures`. This header explains most of Sema’s body-local bookkeeping strategy.
