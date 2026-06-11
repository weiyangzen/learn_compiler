## `sources/llvm-project/llvm/include/llvm/IR/DerivedTypes.h`
Purpose: declares LLVM IR “derived” type classes layered on `Type`: integers/bytes, functions, structs, arrays, vectors, pointers, and target extension types. Most constructors are uniquing factories, so identity and caching are context-driven.

Important symbols/configuration: `IntegerType` and `ByteType` store bit width in `SubclassData`; `FunctionType` stores return type in `ContainedTys[0]` plus params/vararg bit; `StructType` packs state into `SCDB_*` flags for body/packed/literal/sized/scalable-target-ext properties; `VectorType` abstracts fixed vs scalable vectors via `ElementCount`; `PointerType` is explicitly moving toward opaque pointers, with pointee-based `get()` deprecated; `FunctionCallee` is the transition helper away from `PointerType::getElementType()`.

Dependencies/integration: tightly coupled to `Type`, `LLVMContext`, `Value`, `APInt`, `Error/Expected`, and `TypeSize`. This header is the API surface used throughout IR construction, type validation, DataLayout-sensitive code, and opaque-pointer migration.

Risks: many APIs assert preconditions rather than returning errors (`getTruncatedType`, vector halving, index bounds). `StructType` recursion/sizedness rules are subtle, especially around opaque identified structs and scalable vectors. `TargetExtType` is intentionally opaque to most target-independent code, so misuse usually comes from assuming layout or legality beyond `hasProperty()`/`getLayoutType()`.

Study notes: track which types are uniqued structurally (`IntegerType`, literal structs, arrays/vectors/pointers) versus identified (`StructType::create`). Also note the inline `Type::*` forwarding helpers here; they reveal which `Type` queries are just thin casts to specific subclasses.

## `sources/llvm-project/llvm/include/llvm/IR/DerivedUser.h`
Purpose: provides a sanctioned but discouraged escape hatch for code outside `lib/IR` to subclass `User` and reuse LLVM use-def machinery.

Important symbols/configuration: `DerivedUser` only adds a stored `DeleteValueTy` callback and forwards `Type`, value kind (`VK`), and allocation info into `User`.

Dependencies/integration: depends on `llvm/IR/User.h`; `Value` is a friend, so destruction/lifetime is coordinated with core IR internals rather than normal public inheritance patterns.

Risks: the file explicitly calls this a loophole. Extending `User` outside `lib/IR` means external code depends on internal object layout/lifetime conventions, which is fragile across API evolution.

Study notes: this header is intentionally minimal; the important takeaway is policy, not mechanics. If a class can avoid inheriting `User`, LLVM wants that.

## `sources/llvm-project/llvm/include/llvm/IR/DiagnosticHandler.h`
Purpose: defines the base callback object for LLVM diagnostic routing from `LLVMContext`.

Important symbols/configuration: `DiagnosticHandler` stores `DiagnosticContext`, a `HasErrors` flag, and a C-API-compatible `DiagHandlerCallback`. `handleDiagnostics()` default behavior is “invoke callback if present, else return false.” The `is*RemarkEnabled()` virtuals gate optimization remark emission by pass.

Dependencies/integration: consumes `DiagnosticInfo` objects and is designed to be installed into `LLVMContext`. It bridges C API usage and richer C++ subclass-based handlers.

Risks: derived classes are expected to override `handleDiagnostics()` instead of also relying on `DiagHandlerCallback`; mixing both could create confusing ownership/dispatch behavior. `HasErrors` is just state storage here, not automatic severity tracking.

Study notes: the important contract is the boolean return from `handleDiagnostics()`: `false` asks `LLVMContext::diagnose()` to fall back to default printing with severity prefixes.

## `sources/llvm-project/llvm/include/llvm/IR/DiagnosticInfo.h`
Purpose: declares LLVM’s diagnostic taxonomy and the concrete payload types used across IR, codegen, profiling, optimization remarks, and source-manager-originated errors.

Important symbols/configuration: `DiagnosticSeverity` and `DiagnosticKind` define the global classification space, including a plugin extension range via `getNextAvailablePluginDiagnosticKind()`. `DiagnosticInfo` is the polymorphic base with immutable kind/severity and a pure virtual `print()`. Large families include generic diagnostics, location-aware diagnostics (`DiagnosticInfoWithLocationBase`), optimization remarks (`DiagnosticInfoOptimizationBase` and IR-specific subclasses), parser/instrumentation/unsupported/misexpect/dontcall diagnostics, and C binding wrappers via `DEFINE_SIMPLE_CONVERSION_FUNCTIONS`.

Dependencies/integration: deeply tied to `Function`, `Instruction`, `Module`, debug metadata (`DebugLoc`, `DIFile`, `DISubprogram`, `MDNode`), `SourceMgr`, PGO/sample profile data, and the remark streaming/printer infrastructure. Optimization remarks here are what pass pipelines emit and what handlers/printers consume.

Risks: many classes store `const Twine &` or other referenced objects without copying; lifetime must outlive the diagnostic object. Plugin kind allocation is dynamic, so stable cross-plugin numeric IDs are not implied. Kind mismatches are easy to introduce in subclasses; e.g. `classof()` relies entirely on the declared enum values.

Study notes: focus on the layering. `DiagnosticInfoOptimizationBase` is the most structurally important piece: it carries pass name, remark name, hotness, serialized arguments, verbosity flags, and the `operator<<` streaming API used by passes. The location abstraction (`DiagnosticLocation`) is also a key bridge from IR debug info to user-facing messages.

## `sources/llvm-project/llvm/include/llvm/IR/DiagnosticPrinter.h`
Purpose: declares the formatting backend interface for diagnostics and one concrete printer targeting `raw_ostream`.

Important symbols/configuration: `DiagnosticPrinter` is an abstract streaming interface with overloads for primitive types, strings, `Twine`, IR objects (`Value`, `Module`), and `SMDiagnostic`. `DiagnosticPrinterRawOStream` implements all operators against a referenced `raw_ostream`.

Dependencies/integration: every `DiagnosticInfo::print()` implementation writes through this abstraction, which decouples diagnostic payloads from final presentation.

Risks: custom printers must implement a fairly broad overload surface to be complete. Because `Twine` is lazy, printers must consume it immediately rather than storing references.

Study notes: this is intentionally presentation-only; all policy and filtering live in `DiagnosticHandler`/`DiagnosticInfo`.

## `sources/llvm-project/llvm/include/llvm/IR/Dominators.h`
Purpose: declares the dominator tree analysis API for LLVM IR basic blocks, plus associated passes, graph traits, and incremental update hooks.

Important symbols/configuration: `DominatorTree` derives from `DominatorTreeBase<BasicBlock, false>` and adds overloads for dominance over `Use`, `Value`, `Instruction`, `BasicBlockEdge`, reachability for `Use`, nearest common dominator for instructions, and graph visualization. `DomTreeBuilder` exposes templated calculate/update/verify entry points for forward and post-dominators. `DominatorTreeAnalysis`, printer/verifier passes, and `DominatorTreeWrapperPass` cover new and legacy pass managers. `VerifyDomInfo` is a global opt-in expensive checker.

Dependencies/integration: relies on CFG headers, generic dom tree support, pass managers, and update structures from `CFGUpdate`/`CFGDiff`. Many SSA correctness and transformation legality checks depend on these APIs.

Risks: unreachable-block behavior is deliberately loose; callers must handle `getNode()==nullptr` and not assume stable presence of unreachable blocks. Incremental updates are supported, but stale block numbering/CFG assumptions can invalidate dependent analyses.

Study notes: the specialized dominance queries over `Use` and `Instruction` matter more than basic block dominance in SSA transforms, especially around invokes, self-uses, and edge dominance.

## `sources/llvm-project/llvm/include/llvm/IR/DroppedVariableStats.h`
Purpose: base support for collecting and reporting debug-variable drops across optimization passes.

Important symbols/configuration: `VarID` is a tuple of `(scope, inlined-at scope, local variable)` used as a stable debug-variable identity. `DroppedVariableStats` tracks before/after sets per function in nested pass stacks, visited scopes, and inlined-at maps keyed by function name. Core workflow methods are `setup()`, `run()`, `calculateDroppedStatsAndPrint()`, and false-positive filtering via `updateDroppedCount()`.

Dependencies/integration: depends on debug metadata classes (`DIScope`, `DILocalVariable`, `DILocation`, `DebugLoc`) plus `Function`. It is abstract over IR vs MIR through `visitEveryInstruction()` and `visitEveryDebugRecord()`.

Risks: the matching logic is scope- and inline-chain-sensitive, so incorrect population can overcount drops or miss false positives. Stacked state implies nesting/reentrancy concerns when passes invoke other passes.

Study notes: this header mainly defines the state model. The important concept is that “dropped variable” is not just missing `dbg_value`; it is checked against scope/inlining relationships to avoid spurious reports.

## `sources/llvm-project/llvm/include/llvm/IR/DroppedVariableStatsIR.h`
Purpose: IR-specific implementation of dropped debug-variable statistics, wired into pass instrumentation callbacks.

Important symbols/configuration: `DroppedVariableStatsIR` adds `runBeforePass`, `runAfterPass`, `registerCallbacks`, function/module-specific runners, and IR overrides for iterating instructions and debug records. `unwrapIR(Any)` indicates pass instrumentation receives erased IR units and this class downcasts them.

Dependencies/integration: depends on `DroppedVariableStats`, `PassInstrumentationCallbacks`, `Function`, `Module`, `Any`, and `DILocation`. It is designed to observe pass execution rather than transform IR itself.

Risks: correctness depends on pass instrumentation boundaries matching the intended before/after snapshots. Module-level and function-level passes are both handled, so duplicated or mismatched reporting is a possible failure mode if callbacks are registered incorrectly.

Study notes: the split between “populate state” and “calculate/report” mirrors the base class design; this file is mostly the adapter layer for IR pass pipelines.

## `sources/llvm-project/llvm/include/llvm/IR/EHPersonalities.h`
Purpose: centralizes classification and capability queries for exception-handling personalities.

Important symbols/configuration: `EHPersonality` enumerates supported runtimes/ABIs (`GNU_*`, `MSVC_*`, `CoreCLR`, `Rust`, `Wasm_CXX`, etc.). Query helpers include `classifyEHPersonality`, `getEHPersonalityName`, `getDefaultEHPersonality`, plus inline predicates for asynchronous EH, funclet EH, scoped EH, and “no-op without invoke”. `colorEHFunclets()` computes funclet membership.

Dependencies/integration: tied to `Function`, `Value`, `Triple`, and EH CFG analysis (`BasicBlock`, `DenseMap`, `TinyPtrVector`). Used by IR/codegen passes that need EH lowering behavior or cleanup legality.

Risks: `Unknown` personalities default conservatively in some places and optimistically in others; consumers must not over-assume support. Funclet coloring is explicitly expensive.

Study notes: the inline predicates encode important ABI distinctions used by lowering passes; they are the quickest way to understand why Windows/CoreCLR EH paths diverge from Itanium-style EH.

## `sources/llvm-project/llvm/include/llvm/IR/FMF.h`
Purpose: defines compact storage and manipulation of floating-point fast-math flags.

Important symbols/configuration: `FastMathFlags` stores seven bits: reassoc, no-nans, no-infs, no-signed-zeros, reciprocal, contract, approx-func. `AllFlagsMask` and `getFast()` represent full “fast” mode. There are per-flag getters/setters, bitwise combination operators, `print()`, plus specialized combiners `intersectRewrite()` and `unionValue()`.

Dependencies/integration: used by FP-producing IR instructions and constrained-FP helpers; comments note it must fit into `Value::SubclassOptionalData`, which is the storage constraint.

Risks: the storage budget is exhausted; extending FMF semantics requires representation changes. The helper combiners intentionally preserve only subsets of flags, so using plain `|`/`&` vs semantic combiners changes meaning.

Study notes: distinguish rewrite permissions (`AllowReassoc`, `AllowReciprocal`, `AllowContract`, `ApproxFunc`) from value facts (`NoNaNs`, `NoInfs`, `NoSignedZeros`); LLVM treats them differently during transforms.

## `sources/llvm-project/llvm/include/llvm/IR/FPEnv.h`
Purpose: describes constrained floating-point environment controls and helper predicates.

Important symbols/configuration: `fp::ExceptionBehavior` models constrained intrinsic exception modes (`ignore`, `maytrap`, `strict`). Conversion helpers map strings to/from `RoundingMode` and `ExceptionBehavior`. Other helpers test default environment, map strictfp instructions to constrained intrinsic IDs, check whether a rounding mode may equal a queried mode, and whether signaling NaNs can be ignored (`canIgnoreSNaN`).

Dependencies/integration: couples `FloatingPointMode.h`, `FMF.h`, `Instruction`, and `Intrinsic::ID`. This header is a key bridge between LLVM IR metadata/string forms and semantic enums.

Risks: conversions return `std::optional`, so invalid strings are a normal case and must be checked. `canIgnoreSNaN()` combines FP environment and FMF facts; ignoring either side can mis-model exceptions.

Study notes: `getConstrainedIntrinsicID()` is the operational hook for strict FP lowering; the rest are mostly encoding/legality helpers.

## `sources/llvm-project/llvm/include/llvm/IR/FixedMetadataKinds.def`
Purpose: X-macro source of fixed metadata kind IDs and their canonical string names.

Important symbols/configuration: requires client definition of `LLVM_FIXED_MD_KIND(EnumID, Name, Value)` and expands it for reserved IDs like `dbg`, `tbaa`, `prof`, `llvm.loop`, `callback`, `memprof`, `kcfi_type`, `alloc_token`, `nofpclass`, `inline_history`, and others.

Dependencies/integration: consumed by code generating enums/tables in LLVMContext/metadata infrastructure. Numeric IDs here are ABI-like within LLVM internals because many fast paths use fixed IDs instead of dynamic lookup.

Risks: numeric stability matters. Reordering or reassigning values would break code assuming these fixed IDs.

Study notes: this file is declarative, but it reveals which metadata kinds LLVM treats as built-in rather than user-extensible/dynamic.

## `sources/llvm-project/llvm/include/llvm/IR/FixedPointBuilder.h`
Purpose: templated helper for lowering fixed-point arithmetic and conversions into LLVM IR using an `IRBuilder`-like interface.

Important symbols/configuration: `FixedPointBuilder<IRBuilderTy>` wraps a builder and implements conversion helpers (`CreateFixedToFixed`, `CreateFixedToInteger`, `CreateIntegerToFixed`, `CreateFixedToFloating`, `CreateFloatingToFixed`) and arithmetic/comparison/shift ops. It uses `FixedPointSemantics`, `APFixedPoint`, and saturation-aware intrinsics like `sadd_sat`, `smul_fix_sat`, `fptosi_sat`, etc. `Convert()` is the core routine handling scale changes, sign extension/truncation, and saturation clamping.

Dependencies/integration: depends on `IRBuilder`, integer/fp constants, fixed-point semantics classes, and LLVM intrinsics. It is a frontend/lowering utility rather than a core IR type.

Risks: semantics are subtle around signedness, padded unsigned saturation, scale adjustments, and right-shift rounding toward zero for signed integer conversion. It assumes the caller supplies correct `FixedPointSemantics`; there is little defensive validation.

Study notes: the most important design choice is “operate in a common widened semantic, then convert back.” Also note the difference between non-saturating integer ops built from generic IR and saturating ones lowered to explicit intrinsics.

## `sources/llvm-project/llvm/include/llvm/IR/Function.h`
Purpose: declares the core `Function` IR object, representing a global function definition/declaration, its blocks, arguments, attributes, metadata, profile data, and various IR/codegen-facing properties.

Important symbols/configuration: `Function` derives from `GlobalObject` and `ilist_node<Function>`. Internals include lazily materialized `Argument` storage, `BasicBlock` list, block numbering/epoch state, `AttributeList`, preferred alignment, symbol table, and subclass bits for lazy arguments/prefix/prologue/personality/calling convention/GC. The API surface is large: creation helpers, intrinsic/libfunc caches, calling convention, entry counts/import GUIDs, GC name, exhaustive attribute add/remove/query methods, memory effect helpers, unwind/personality/prefix/prologue data, CFG viewing, block splicing/erasure, debug subprogram attachment, address-taken/deadness checks, and alignment/vscale queries.

Dependencies/integration: this is one of the central IR nodes and depends on almost every IR subsystem: blocks, arguments, attributes, calling conventions, debug info, metadata, profile annotations, DataLayout, CFG viewers, intrinsics, library info, and pass analyses.

Risks: many state bits and lazy behaviors exist behind innocuous accessors. Block numbering has an explicit epoch because analyses can silently become stale after renumbering. Attribute APIs are numerous and index-sensitive; mixing function/return/parameter index spaces is easy to get wrong. Body deletion and splicing mutate ownership deeply and can invalidate analyses.

Study notes: read this as three layers: global symbol semantics (`GlobalObject`), CFG/body ownership (`BasicBlocks`, arguments), and optimization/codegen contracts (attributes, profile data, personality, memory effects). The inline comments on subclass-data bit layout are especially useful for understanding serialized state density.

## `sources/llvm-project/llvm/include/llvm/IR/FunctionProperties.def`
Purpose: X-macro inventory of function metrics/properties used elsewhere to generate enums, storage, or reporting code.

Important symbols/configuration: defines `FUNCTION_PROPERTY` and optional `DETAILED_FUNCTION_PROPERTY` expansions for counts such as basic blocks, conditional reachability, uses, direct calls, loads/stores, loop depth, instruction totals, block size buckets, operand class counts, CFG edge counts, branch/switch counts, intrinsic/call categories, and return-type categories.

Dependencies/integration: meant to be included by code that provides the macro expansions. This keeps the property list centralized.

Risks: no include guard by design; consumers must define macros correctly and expect repeated inclusion. Names become part of generated code contracts, so renames ripple outward.

Study notes: this file is not implementation, but it gives a concise picture of what LLVM considers interesting function-shape features for analytics or heuristics.

## `sources/llvm-project/llvm/include/llvm/IR/GCStrategy.h`
Purpose: describes garbage-collector-specific codegen strategy objects selected by a function’s `gc` attribute.

Important symbols/configuration: `GCStrategy` stores a registered strategy `Name` and booleans for `UseStatepoints`, `UseRS4GC`, `NeededSafePoints`, and `UsesMetadata`. Virtual `isGCManagedPointer()` allows a collector to classify pointer types under statepoints. `GCRegistry` is the plugin/registration mechanism, and `getGCStrategy()` looks up by name.

Dependencies/integration: ties into `GCModuleInfo`, collector metadata analysis, statepoint rewriting, and registry infrastructure. The strategy object is context-owned and meant to be immutable.

Risks: comments make clear the API straddles old `gc.root` and newer `gc.statepoint` paths, with current bias toward root-era options. Misconfigured combinations, especially `UseRS4GC` without `UseStatepoints`, are guarded by assertions.

Study notes: the key architectural role is declarative policy: collectors advertise what the pipeline should do, rather than each pass hardcoding collector names.

## `sources/llvm-project/llvm/include/llvm/IR/GEPNoWrapFlags.h`
Purpose: compact representation of nowrap-style semantic flags on `getelementptr`.

Important symbols/configuration: flags are `inbounds`, `nusw`, and `nuw`, with the invariant that `inbounds` implies `nusw`. Factory helpers create canonical combinations; mutators remove individual properties while preserving invariants. `intersectForOffsetAdd()` and `intersectForReassociate()` compute safe flag propagation when combining/reassociating GEPs.

Dependencies/integration: used by GEP instructions/constant expressions and transforms that fold/reassociate address arithmetic.

Risks: the semantics are stricter than plain bitwise set membership. In particular, reassociation loses everything unless `nuw` survives, and dropping `inbounds` may also force dropping `nusw`. Treating these as ordinary flags is incorrect.

Study notes: this file encodes LangRef semantics directly in small helper methods; those helpers are the important part, not just the bit container.

## `sources/llvm-project/llvm/include/llvm/IR/GVMaterializer.h`
Purpose: abstract interface for lazy or incremental materialization of globals/modules from serialized inputs.

Important symbols/configuration: pure virtuals `materialize(GlobalValue*)`, `materializeModule()`, `materializeMetadata()`, `setStripDebugInfo()`, and `getIdentifiedStructTypes()` define the contract.

Dependencies/integration: used by bitcode or other module loaders that want random access/lazy loading. `StructType` recovery is explicitly part of the API, which matters for identified type bookkeeping.

Risks: materialization is error-returning and partial; consumers must handle failures and partially loaded state carefully. Debug stripping is mutable loader policy exposed through the same object.

Study notes: this is a narrow boundary interface. The presence of both per-GV and whole-module materialization shows LLVM supports on-demand loading as a first-class workflow.

## `sources/llvm-project/llvm/include/llvm/IR/GenericConvergenceVerifierImpl.h`
Purpose: template implementation of the verifier for static convergence-control-token rules, shared between IR and MIR specializations.

Important symbols/configuration: defines local `Check`/`CheckOrNull` macros for fail-fast reporting. `visit()` methods inspect convergence intrinsics/operations, enforce placement/token-use rules, and classify functions as controlled vs uncontrolled convergence. `verify()` performs dominance-based liveness/nesting checks over reverse post-order CFG traversal, using locally computed `CycleInfo` and per-block live-token stacks. `CycleHearts` tracks unique loop-token uses for reducible cycles.

Dependencies/integration: depends on `GenericConvergenceVerifier`, postorder traversal, `IntrinsicInst`, dominance, cycle info, and a context specialization that provides printing/query hooks.

Risks: correctness depends on subtle dominance and cycle semantics, especially for loop tokens used outside the defining cycle. The verifier rejects mixing controlled and uncontrolled convergence in one function. Because this is template implementation code, inclusion discipline matters; the header explicitly warns not to include it casually.

Study notes: the central model is “tokens form well-nested regions validated via dominance plus cycle-heart rules,” not just simple def-use checking.

## `sources/llvm-project/llvm/include/llvm/IR/GenericFloatingPointPredicateUtils.h`
Purpose: template utilities to reason about floating-point compare predicates in terms of `llvm.is.fpclass`-style class masks and floating-point mode details.

Important symbols/configuration: `GenericFloatingPointPredicateUtils<ContextT>` exposes `fcmpToClassTest()` and `fcmpImpliesClass()` overloads that derive tested values plus true/false `FPClassTest` masks from `fcmp` predicates against constants or class sets. Helpers consult denormal mode, match constant floats, and optionally look through `fabs`.

Dependencies/integration: pulls in `APFloat`, `FloatingPointMode`, `Instructions.h`, and uses context-specific `ValueRefT`/`FunctionT`. Intended for generic IR-like analyses/folds rather than concrete IR only.

Risks: logic is intentionally partial; many cases return `{Invalid, fcAllFlags, fcAllFlags}` when exact reasoning is unavailable. Results depend on denormal handling and source transformations like `fabs`, so using the helpers without matching the intended mode/source assumptions can miscompile.

Study notes: this file is a classification engine, not a simplifier by itself. The useful mental split is exact class-test recognition vs weaker implication masks.

## `sources/llvm-project/llvm/include/llvm/IR/GetElementPtrTypeIterator.h`
Purpose: iterator utility for walking the sequence of types traversed by a GEP’s indices.

Important symbols/configuration: `generic_gep_type_iterator` stores operand position plus a `PointerUnion<StructType *, VectorType *, Type *>` describing either the current outer aggregate or current element type. `getIndexedType()` returns the type addressed by the current index; `isStruct`/`isVector`/`isSequential` and `getSequentialElementStride()` expose layout-relevant properties. Free helpers create iterators from `User`/`GEPOperator` or generic arrays of indices.

Dependencies/integration: depends on `DataLayout`, `DerivedTypes`, `Operator`, `User`, and `PointerUnion`. It is used by GEP analysis, folding, and offset computation logic.

Risks: the iterator’s semantics are nontrivial because the stored `CurTy` is sometimes an outer type and sometimes the current element type. The comments explicitly note this historical complexity and that `operator*()` is intentionally absent to avoid semantic confusion.

Study notes: arrays and top-level pointer stepping are treated as “flat sequential” indexing, while structs require outer-type knowledge for field lookup. Vector handling is separate because vector layout is packed differently from arrays.

## `sources/llvm-project/llvm/include/llvm/IR/GlobalAlias.h`
Purpose: declares `GlobalAlias`, the IR node for alias symbols to globals/functions.

Important symbols/configuration: `GlobalAlias` derives from `GlobalValue` and `ilist_node<GlobalAlias>`, owns exactly one operand (the aliasee), and provides multiple `create()` overloads that infer parent/type/address space from inputs. `setAliasee`, `getAliasee`, and `getAliaseeObject()` expose the target. `isValidLinkage()` restricts legal linkages.

Dependencies/integration: integrates with `Module` symbol tables, `Constant` operands, and global-value attribute copying. Alias nodes participate in global IR and object-file symbol semantics rather than function bodies.

Risks: aliasees are `Constant*`, not necessarily direct `GlobalObject*`, so callers often need `getAliaseeObject()` to peel through wrappers safely. Linkage legality is constrained.

Study notes: operand storage is intrusive and fixed-size, which matches the simple “one aliasee” data model.

## `sources/llvm-project/llvm/include/llvm/IR/GlobalIFunc.h`
Purpose: declares `GlobalIFunc`, the IR representation of ELF indirect functions resolved at runtime by a resolver.

Important symbols/configuration: `GlobalIFunc` is a final `GlobalObject` with one operand: the resolver `Constant*`. Key APIs are `create()`, `getResolver()`, `setResolver()`, `getResolverFunction()` for peeling resolver expressions to a `Function`, and `applyAlongResolverPath()` to visit base objects and aliases along resolver-related indirection.

Dependencies/integration: ties into `Module`, `GlobalObject`, ELF ifunc semantics, and constant-expression/alias resolution.

Risks: the resolver may be wrapped in `ConstantExpr` or aliases, so direct resolver inspection is insufficient. Valid linkage set is narrower than general globals.

Study notes: `applyAlongResolverPath()` signals that resolver identity often requires chasing a chain, which matters for analyses and transformations touching ifuncs.

## `sources/llvm-project/llvm/include/llvm/IR/GlobalObject.h`
Purpose: common base for independent global definitions with storage/code identity, specifically functions, global variables, and ifuncs.

Important symbols/configuration: extends `GlobalValue` with alignment encoding, section/comdat handling, metadata attachment indexing, and vcall visibility metadata. Important APIs include `getAlign`/`setAlignment`, `hasSection`/`getSection`/`setSection`/`setSectionPrefix`, `getComdat`/`setComdat`, metadata accessors/copying, `addTypeMetadata`, `setVCallVisibilityMetadata`, `getVCallVisibility`, and `canIncreaseAlignment()`.

Dependencies/integration: central to object-file-facing IR properties: sections, comdats, metadata, alignment, and devirtualization metadata. It relies on `Value` metadata infrastructure and `Comdat`.

Risks: alignment and other subclass data are bit-packed into limited storage. Section presence is tracked indirectly through subclass bits and context-managed storage, so direct assumptions about empty strings vs unset state are unsafe. Metadata copy helpers can adjust offsets, which is easy to misuse if the consumer forgets object-layout context.

Study notes: this class is the point where pure IR symbols pick up object-file concerns. Its metadata APIs are broader than instruction metadata because globals also carry type metadata and vcall visibility used by LTO/devirtualization.
