## `sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/OMPKinds.def`
- Purpose: X-macro registry for OpenMP frontend/runtime metadata. It centralizes runtime type aliases, array/struct/function type shapes, ICV metadata, runtime entrypoints, IR attribute presets, ident flags, cancel/default/proc-bind enums, context traits, requires traits, and assume-clause descriptors.
- Important symbols/configuration: macro families such as `OMP_TYPE`, `OMP_STRUCT_TYPE`, `OMP_FUNCTION_TYPE`, `OMP_RTL`, `OMP_RTL_ATTRS`, `OMP_IDENT_FLAG`, `OMP_TRAIT_*`, and `OMP_ASSUME_CLAUSE`. The file is explicitly “under transition to `OMP.td`”, so directive/clause enumeration has already moved out.
- Dependencies: assumes surrounding includer provides `Ctx`, `M`, `DefaultTargetAS`, `OptimisticAttributes`, LLVM IR type builders, `AttributeSet`, `MemoryEffects`, `CaptureInfo`, etc. This file is not standalone C++; it is meant to be re-included under different macro definitions.
- Integration role: drives consistent enum/type/function-table generation across OpenMP codegen and runtime-call lowering. The `OMP_RTL`/`OMP_RTL_ATTRS` blocks are especially ABI-relevant because they define signatures and optimizer-visible attributes for OpenMP and target offload runtime calls.
- Risks: macro misuse or include-context drift can silently generate inconsistent declarations; duplicated data exists conceptually with runtime headers (`ident_t` flags note this explicitly); long runtime lists are easy to desynchronize from actual runtime ABI; some attribute sets are conditionally optimistic and can affect optimization behavior.
- Study notes: read by logical block, not top-to-bottom as a normal header. The runtime section splits into signature declaration (`OMP_RTL`) and attribute declaration (`OMP_RTL_ATTRS`), and the trait sections encode OpenMP context selector/property spaces in a form suitable for enum/string-table generation.

## `sources/llvm-project/llvm/include/llvm/FuzzMutate/FuzzerCLI.h`
- Purpose: shared CLI surface for LLVM fuzz targets, bridging LLVM `cl::opt` parsing and libFuzzer-compatible argument handling.
- Important symbols: `parseFuzzerCLOpts`, `handleExecNameEncodedBEOpts`, `handleExecNameEncodedOptimizerOpts`, `FuzzerTestFun`, `FuzzerInitFun`, `runFuzzerOnInputs`.
- Dependencies: lightweight header with only `Compiler.h`, `DataTypes.h`, `stddef.h`, and forward-declared `StringRef`.
- Integration role: lets fuzz targets run both under libFuzzer and as standalone CLIs. The executable-name helpers encode backend/optimizer setup in `argv[0]`, which is useful in environments that cannot pass normal flags.
- Risks: behavior depends on argument ordering around `-ignore_remaining_args=1`; executable-name encoding is convention-based and easy to make inconsistent across fuzzers; `runFuzzerOnInputs` assumes libFuzzer-style input discovery semantics.
- Study notes: this header is policy-only, not implementation-heavy. The key interface boundary is “normal LLVM option parsing” versus “fuzzer harness invocation”.

## `sources/llvm-project/llvm/include/llvm/FuzzMutate/IRMutator.h`
- Purpose: top-level IR mutation framework for fuzzing LLVM bitcode/modules.
- Important symbols: `IRMutationStrategy` virtual interface; `IRMutator` with `AllowedTypes`, strategy list, `getModuleSize`, `mutateModule`; concrete strategies such as `InjectorIRStrategy`, `InstDeleterIRStrategy`, `InstModificationIRStrategy`, `InsertFunctionStrategy`, `InsertCFGStrategy`, `InsertPHIStrategy`, `SinkInstructionStrategy`, `ShuffleBlockStrategy`; helpers `parseModule`, `writeModule`, `parseAndVerify`.
- Dependencies: ties together `OpDescriptor`, `RandomIRBuilder`, LLVM IR classes, and `llvm_unreachable`. Uses `std::function`, `std::optional`, `unique_ptr`, `vector`.
- Integration role: this is the main orchestration API for IR fuzzing. Strategies define localized mutation logic while `IRMutator` handles weighted selection and module-size budgeting.
- Risks: strategy selection depends on weight heuristics, so poor weights can starve useful mutations; several comments imply size-control and validity constraints are heuristic rather than guaranteed; parsing/writing helpers are fuzzer-facing and must tolerate malformed input.
- Study notes: the base class defaults to forwarding mutations down the IR hierarchy, so missing overrides matter. `InsertCFGStrategy` is the most structurally invasive piece in this header; serialization helpers are separate from mutation itself.

## `sources/llvm-project/llvm/include/llvm/FuzzMutate/OpDescriptor.h`
- Purpose: declarative description layer for IR operations that the mutator can synthesize.
- Important symbols: `makeConstantsWithType`, `SourcePred`, `OpDescriptor`, and many inline predicate factories such as `onlyType`, `anyType`, `anyIntType`, `anyPtrType`, `matchFirstType`, `matchSecondType`, `matchFirstLengthWAnyType`, `anyAggregateType`, `anyVectorType`.
- Dependencies: LLVM IR type/value hierarchy, constants, vectors, poison values, and `report_fatal_error`.
- Integration role: `SourcePred` is the core operand-selection abstraction. An `OpDescriptor` combines weighted operand predicates with a `BuilderFunc` that emits the actual instruction/value.
- Risks: default constant generation for `SourcePred(Pred, std::nullopt)` can `report_fatal_error` if no base type matches; pointer constant generation currently uses poison pointers and has TODOs about realism/opaque pointers; predicate assertions assume callers respect operand ordering.
- Study notes: this header is more about operand search space than instruction building. The `Cur` operand list represents partially-built operations, so many predicates are intentionally stateful across operand positions.

## `sources/llvm-project/llvm/include/llvm/FuzzMutate/Operations.h`
- Purpose: declarations for stock `OpDescriptor` builders and grouped descriptor-population routines.
- Important symbols: category populators like `describeFuzzerIntOps`, `describeFuzzerFloatOps`, `describeFuzzerControlFlowOps`, `describeFuzzerPointerOps`, `describeFuzzerAggregateOps`, `describeFuzzerVectorOps`, `describeFuzzerUnaryOperations`, `describeFuzzerOtherOps`; per-op factories like `binOpDescriptor`, `cmpOpDescriptor`, `gepDescriptor`, `shuffleVectorDescriptor`.
- Dependencies: layered directly on `OpDescriptor.h` plus LLVM instruction enums/types.
- Integration role: supplies the default operation catalog used by mutators such as `InjectorIRStrategy::getDefaultOps()`.
- Risks: descriptor correctness is critical because the rest of the mutator assumes builders and operand predicates are aligned; the API exposes weights at descriptor-construction time, so bad defaults can distort fuzz coverage.
- Study notes: this file is an index of mutation primitives rather than logic. Cross-reference with `OpDescriptor` for operand semantics and with `IRMutator` for strategy consumption.

## `sources/llvm-project/llvm/include/llvm/FuzzMutate/Random.h`
- Purpose: generic random-sampling utilities used by fuzz mutation code.
- Important symbols: `uniform<T>(Gen, Min, Max)`, `uniform<T>(Gen)`, `ReservoirSampler`, and `makeSampler` overloads.
- Dependencies: `<random>`, `std::uniform_int_distribution`, `std::numeric_limits`; `raw_ostream` is included but not used in the visible header.
- Integration role: `ReservoirSampler` supports weighted single-choice selection from ranges with unknown size, matching common mutator needs when traversing IR.
- Risks: `TotalWeight` is `uint64_t` and can theoretically overflow under extreme accumulation; `Selection` requires default construction/assignment of `T`; callers must not dereference empty samplers.
- Study notes: the weighted reservoir rule is `uniform(1, TotalWeight) <= Weight`. The helper overload set makes it easy to start empty, from a range, or from one weighted item.

## `sources/llvm-project/llvm/include/llvm/FuzzMutate/RandomIRBuilder.h`
- Purpose: stateful helper for constructing or finding random IR values, sinks, globals, and functions during mutation.
- Important symbols: `RandomEngine` alias (`std::mt19937`), `RandomIRBuilder` fields `Rand`, `KnownTypes`, `MinArgNum`, `MaxArgNum`, `MinFunctionNum`; source/sink enums; APIs like `createStackMemory`, `findOrCreateGlobalVariable`, `findOrCreateSource`, `newSource`, `connectToSink`, `newSink`, `findPointer`, `randomType`, `createFunctionDeclaration/Definition`.
- Dependencies: forward-declared IR classes and `fuzzerop::SourcePred`; uses `ArrayRef`, `SmallVector`, `<random>`.
- Integration role: execution engine underneath higher-level mutation strategies. It encapsulates how mutations discover existing IR anchors versus synthesizing new ones.
- Risks: many operations are probabilistic and may create new globals/allocas/functions as side effects; source/sink selection policy is encoded by enums and hidden implementation, so mutation reproducibility depends heavily on this class; `KnownTypes` limits what constants/types can be created.
- Study notes: this is the main “construction toolbox” for strategies. Separate “source” and “sink” APIs mirror dataflow growth in either direction.

## `sources/llvm-project/llvm/include/llvm/HTTP/HTTPClient.h`
- Purpose: declaration of a minimal outbound HTTP client abstraction.
- Important symbols: `HTTPMethod` (currently only `GET`), `HTTPRequest`, `HTTPResponseHandler`, `HTTPClient`.
- Dependencies: LLVM `SmallString`, `SmallVector`, `Error`, `MemoryBuffer`, plus `<chrono>` and `<optional>`. Backend state is conditionally stored as `void *Handle` under `LLVM_ENABLE_CURL` or `_WIN32`.
- Integration role: provides a cross-platform request/streaming-response API with explicit initialization lifecycle and pluggable body-chunk handling.
- Risks: feature availability is compile-time gated; global init/cleanup must run single-threaded; `PinnedCertFingerprint` is documented as WinHTTP-only; only `GET` is modeled in the visible enum, so API surface is intentionally narrow.
- Study notes: `HTTPResponseHandler` is body-stream oriented and can abort transfer by returning `Error`. `responseCode()` is stateful on the client instance rather than returned from `perform`.

## `sources/llvm-project/llvm/include/llvm/HTTP/HTTPServer.h`
- Purpose: declaration of a small embeddable HTTP server/routing API.
- Important symbols: `HTTPServerError`, `HTTPServerRequest`, `HTTPResponse`, `StreamingHTTPResponse`, `HTTPRequestHandler`, `HTTPContentProvider`, `streamFile`, `HTTPServer`.
- Dependencies: LLVM `StringRef`, `Error`; backend integration is conditionally compiled with `LLVM_ENABLE_HTTPLIB` and forward declarations for `httplib` types.
- Integration role: supports simple GET routing by regex-like path patterns, fixed or streaming responses, and file streaming. `HTTPServerRequest` is the bridge between backend request state and LLVM-facing handlers.
- Risks: backend availability is optional; routing order is first-match; request headers are explicitly TODO/unimplemented in the visible interface; streaming completion must rely on callback discipline.
- Study notes: `HTTPServerRequest` exposes `UrlPathMatches`, so handler code can consume regex capture groups. `bind` is overloaded for fixed-port and ephemeral-port cases.

## `sources/llvm-project/llvm/include/llvm/HTTP/StreamedHTTPResponseHandler.h`
- Purpose: concrete `HTTPResponseHandler` that streams a successful HTTP body into a `CachedFileStream`.
- Important symbols: `StreamedHTTPResponseHandler`, `CreateStreamFn`, `commit()`, `handleBodyChunk`.
- Dependencies: `HTTPClient.h`, `Support/Caching.h`, `Error`, `Expected`, `unique_ptr`, `std::function`.
- Integration role: adapts streaming HTTP downloads to LLVM’s caching layer. The constructor ties together client state and lazy cache-file creation.
- Risks: `commit()` must be called exactly once before destruction; the cache file is only created after seeing HTTP 200, so callers need to understand status-dependent persistence; correctness depends on observing `Client.responseCode()`.
- Study notes: this is intentionally lifecycle-sensitive. It separates chunk handling from final commit so incomplete/failed transfers do not silently publish cache files.

## `sources/llvm-project/llvm/include/llvm/IR/AbstractCallSite.h`
- Purpose: uniform wrapper over direct calls, indirect calls, and callback-style “hidden” calls mediated through broker functions.
- Important symbols: `AbstractCallSite`, nested `CallbackInfo::ParameterEncodingTy`, constructor from `Use*`, `getCallbackUses`, `isDirectCall`, `isIndirectCall`, `isCallbackCall`, `getCallArgOperandNo`, `getCallArgOperand`, `getCalledOperand`, `getCalledFunction`, plus helpers `forEachCallbackCallSite` and `forEachCallbackFunction`.
- Dependencies: LLVM IR call/instruction/value classes, `ConstantExpr`, `SmallVector`, assertions.
- Integration role: lets analyses reason about callback invocation semantics using the same interface they use for ordinary call sites. The key abstraction is mapping callee parameters back to original call operands.
- Risks: callback mappings are partial by design, so `getCallArgOperand*` may yield `-1`/`nullptr`; correctness depends on metadata-derived `ParameterEncoding`; constant-cast callee uses require special handling and can be subtle.
- Study notes: the first encoding entry is always the callback callee operand, remaining entries map callback parameter positions to broker-call arguments. The constructor-from-`Use` design is important: different uses of the same instruction may define different abstract call sites.

## `sources/llvm-project/llvm/include/llvm/IR/Analysis.h`
- Purpose: core pass-manager types for identifying analyses and tracking preservation/invalidations.
- Important symbols: `AnalysisKey`, `AnalysisSetKey`, `AllAnalysesOn<IRUnitT>`, `CFGAnalyses`, `PreservedAnalyses`, and nested `PreservedAnalysisChecker`.
- Dependencies: `SmallPtrSet`, LLVM ABI/export annotations, forward-declared `Function` and `Module`.
- Integration role: transformation passes return `PreservedAnalyses` to describe what remains valid; analyses query preservation through checker objects and set IDs instead of RTTI.
- Risks: behavior around `abandon()` is stricter than simple non-preservation and overrides set-based preservation; Windows requires explicit template instantiation for `AllAnalysesOn`; misuse of “all preserved” versus explicit abandon can cause stale-analysis bugs.
- Study notes: `PreservedIDs` stores both concrete analysis IDs and set IDs; `NotPreservedAnalysisIDs` wins over preserved sets. `CFGAnalyses` is the standard marker for control-flow-only preservation.

## `sources/llvm-project/llvm/include/llvm/IR/Argument.h`
- Purpose: definition of `llvm::Argument`, the SSA value representing a formal function parameter.
- Important symbols: `Argument(Type*, Name, Function*, ArgNo)`, `getParent`, `getArgNo`, extensive attribute-query APIs (`hasNonNullAttr`, `getDereferenceableBytes`, `getRange`, `hasByValAttr`, `hasSwiftSelfAttr`, `hasNoAliasAttr`, etc.), attribute mutation APIs (`addAttrs`, `addAttr`, `removeAttr`, `removeAttrs`), and `classof`.
- Dependencies: `Value`, `Attributes.h`, `Twine`, `AttributeMask`, `ConstantRange`, `DataLayout`, `MaybeAlign`, `std::optional`.
- Integration role: bridges per-parameter attributes from `Function`/`AttributeList` into a value-centric API used by IR analyses and transforms.
- Risks: many queries assume the argument has a parent function; attribute semantics are nuanced (`nonnull` comment distinguishes poison/undef handling, copy-by-value APIs distinguish stack-copy versus in-memory ABI type); mutating attributes changes ABI/optimization contracts.
- Study notes: this header is heavily attribute-centric. The helper family around byval/byref/inalloca/preallocated captures both calling-convention ABI details and aliasing/memory-model information.

## `sources/llvm-project/llvm/include/llvm/IR/AssemblyAnnotationWriter.h`
- Purpose: callback interface for injecting custom annotations into LLVM assembly printing.
- Important symbols: `AssemblyAnnotationWriter` virtual hooks `emitFunctionAnnot`, `emitBasicBlockStartAnnot`, `emitBasicBlockEndAnnot`, `emitInstructionAnnot`, `printInfoComment`.
- Dependencies: only forward declarations plus `Compiler.h`.
- Integration role: used by assembly writers/printers to let clients decorate `.ll` output without changing core printing logic.
- Risks: comments explicitly warn that emitted text is generally not parseable by the assembly parser; implementations should usually emit comments only.
- Study notes: all hooks default to no-op, so subclasses can override only the granularity they need. `printInfoComment` targets right-of-line comments, while the others inject before/after structural IR entities.

## `sources/llvm-project/llvm/include/llvm/IR/Assumptions.h`
- Purpose: registration and query helpers for string-based LLVM assumptions attached as attributes.
- Important symbols: `AssumptionAttrKey`, `getKnownAssumptionStrings`, `KnownAssumptionString`, `hasAssumption` overloads for `Function`/`CallBase`, `getAssumptions`, `addAssumptions`.
- Dependencies: `DenseSet`, `StringRef`, `StringSet`, forward-declared `Function` and `CallBase`.
- Integration role: provides a centralized set of recognized assumption strings for diagnostics/typo correction and a common API for reading/writing assumption attributes on functions and calls.
- Risks: the known-string registry is global mutable state populated through static object construction; behavior can depend on initialization order across translation units; string assumptions are intentionally open-ended, so callers should distinguish “known” from merely “present”.
- Study notes: `KnownAssumptionString` is a registration mechanism as much as a wrapper type. The API is attribute-based, not metadata-based.

## `sources/llvm-project/llvm/include/llvm/IR/AttributeMask.h`
- Purpose: compact mask type for bulk-removing attributes from `AttrBuilder`, `AttributeSet`, or `AttributeList`.
- Important symbols: `AttributeMask`, internal `bitset<Attribute::EndAttrKinds>`, `TargetDepAttrs`, `addAttribute` overloads, `contains` overloads, constructor from `AttributeSet`.
- Dependencies: `Attributes.h`, `SmallString`, `<bitset>`, `<set>`, assertions.
- Integration role: mutation/removal helper used by attribute APIs when callers want to strip sets of enum and string attributes efficiently.
- Risks: copy constructor is deleted, so usage is move-only/value-restricted; target-dependent attributes are stored in an ordered `std::set`, not a uniqued LLVM structure; only supports membership/removal semantics, not richer attribute-value matching.
- Study notes: the enum-attribute path is bitset-based and cheap; string attributes are tracked separately. It is intentionally asymmetric with `AttrBuilder`, focusing on removal rather than construction.

## `sources/llvm-project/llvm/include/llvm/IR/Attributes.h`
- Purpose: primary IR attribute model for LLVM, spanning individual attributes, immutable attribute sets/lists, mutable builders, and related merge/compatibility utilities.
- Important symbols: `AllocFnKind`, `DeadOnReturnInfo`, `Attribute`, `AttributeSet`, `AttributeList`, `AttrBuilder`, and `AttributeFuncs`. `Attribute::AttrKind` is generated from `Attributes.inc`; many factory/accessor methods encode ABI-relevant integer/type/string/range attributes.
- Dependencies: wide cross-cutting dependency surface: LLVM C API types, ADT utilities, `Alignment`, `CodeGen`, `ModRef`, `ConstantRange`, `MemoryEffects`, `CaptureInfo`, `Type`, `Function`, `Instruction`, plus generated tables.
- Integration role: this header is central IR infrastructure. `Attribute` is the uniqued atom, `AttributeSet`/`AttributeList` are immutable collections, `AttrBuilder` is the mutable staging API, and `AttributeFuncs` contains policy for compatibility, inlining merges, and type legality.
- Risks: API is semantically dense and ABI-sensitive; immutable-returning mutation APIs are easy to misuse if callers ignore returned objects; many attributes have custom packed integer encodings; compatibility/intersection logic can fail with `std::nullopt` when attributes are behaviorally incompatible.
- Study notes: keep the layers straight. `AttributeSet` is one slot’s attributes; `AttributeList` covers function/return/params with special indices; `AttrBuilder` is construction-time only. This header relies on TableGen-generated enums/names but still contains significant hand-written semantic logic.

## `sources/llvm-project/llvm/include/llvm/IR/Attributes.td`
- Purpose: TableGen source of truth for LLVM attribute definitions, placement properties, intersection rules, and selected inline/merge compatibility rules.
- Important symbols/configuration: property classes (`FnAttr`, `ParamAttr`, `RetAttr`, `IntersectPreserve`, `IntersectAnd`, `IntersectMin`, `IntersectCustom`), base classes (`Attr`, `EnumAttr`, `IntAttr`, `TypeAttr`, `StrBoolAttr`, `ComplexStrAttr`, `ConstantRangeAttr`, `ConstantRangeListAttr`), then concrete attribute defs such as `Alignment`, `AllocKind`, `NoAlias`, `Memory`, `Range`, `UWTable`, etc. The file also encodes `CompatRule` and `MergeRule` records.
- Dependencies: consumed by TableGen to generate `Attributes.inc` and likely related compatibility/merge code.
- Integration role: declarative schema behind `Attribute::AttrKind` and many attribute semantics. Placement (`FnAttr`/`ParamAttr`/`RetAttr`) and intersection properties drive API/runtime behavior in `Attributes.h` and implementations.
- Risks: schema mistakes propagate into generated enums and compatibility rules; comments note intentionally conservative omission of some droppable attrs from intersection handling; attribute compatibility for inlining/outlining is partly declarative and partly delegated to named helper functions.
- Study notes: this file is the semantic catalog, not just an enum list. The `CompatRule`/`MergeRule` records are particularly important for understanding why inlining/merging preserves or rejects specific attribute combinations.

## `sources/llvm-project/llvm/include/llvm/IR/AutoUpgrade.h`
- Purpose: declarations for IR/bitcode compatibility upgrade routines used when reading or normalizing older IR constructs.
- Important symbols: `UpgradeIntrinsicFunction`, `UpgradeIntrinsicCall`, `UpgradeInlineAsmString`, `UpgradeCallsToIntrinsic`, `UpgradeGlobalVariable`, `UpgradeModuleFlags`, `UpgradeNVVMAnnotations`, `UpgradeARCRuntime`, `UpgradeSectionAttributes`, `UpgradeFunctionAttributes`, `UpgradeTBAANode`, `UpgradeBitCastInst`, `UpgradeBitCastExpr`, `UpgradeDebugInfo`, `copyModuleAttrToFunctions`, `upgradeInstructionLoopAttachment`, `UpgradeDataLayoutString`, `UpgradeAttributes`, `UpgradeOperandBundles`, plus helper `mayBeOldLoopAttachmentTag`.
- Dependencies: broad forward declarations across IR, metadata, globals, operand bundles, and `AttrBuilder`.
- Integration role: compatibility layer between old serialized IR conventions and current in-memory IR semantics. Many routines target ABI-relevant or codegen-relevant constructs such as intrinsics, attributes, datalayouts, address-space casts, and module flags.
- Risks: upgrades can rewrite both declarations and use sites; some functions may replace calls with non-call instructions or drop stale debug info; partial upgrade ordering matters because module/function/call metadata can interact.
- Study notes: this header is a map of upgrade categories. Intrinsics, attributes, datalayout, metadata, and operand bundles are all handled independently, so studying implementation should follow those buckets rather than this declaration order.
