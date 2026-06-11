## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenACCRecipe.cpp`
- Purpose: implements `OpenACCRecipeBuilderBase`, which synthesizes MLIR OpenACC recipe regions for `private`, `firstprivate`, and `reduction` handling in CIR.
- Important symbols:
  - `createRecipeBlock` builds region block signatures: main operand, optional second operand, then `acc.data_bounds` arguments.
  - `makeAllocaCopy`, `makeBoundsAlloca`, and `makeBoundsInit` construct/initialize shaped temporary storage for bounded arrays/pointers.
  - `createBoundsLoop` creates nested `cir.for`-style traversal over `acc.bounds`, leaving insertion inside the loop body for further emission.
  - `createInitRecipe`, `createFirstprivateRecipeCopy`, `createRecipeDestroySection`, `createReductionRecipeCombiner` populate the standard OpenACC recipe regions.
  - `convertReductionOp` maps Clang `OpenACCReductionOperator` to MLIR OpenACC reduction enums.
- Dependencies: heavily coupled to `CIRGenFunction`, `CIRGenBuilderTy`, CIR ops (`cir::AllocaOp`, `cir::PtrStrideOp`, `cir::LoadOp`, `cir::ScopeOp`), MLIR OpenACC bounds ops, and Clang AST types/decls.
- Integration role: this is the core lowering layer that bridges semantic OpenACC recipe analysis into reusable module-level MLIR recipe ops referenced by later OpenACC data/loop lowering.
- Risks:
  - Many paths explicitly `errorNYI`, notably VLAs, some default-init cases, non-constant array reductions, and missing combiner generation.
  - Several helpers intentionally do not preserve insertion points; callers must understand that contract.
  - Array/pointer bounds logic is nontrivial and relies on reversed type/bounds zipping plus cumulative element math; this is a likely bug surface.
- Study notes: follow the flow `createInitRecipe` -> bounds allocation/init -> optional destroy/copy/combiner. `createBoundsLoop` is the key utility reused by destroy, firstprivate copy, and reduction traversal.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenACCRecipe.h`
- Purpose: declares the OpenACC recipe builder framework and the templated `OpenACCRecipeBuilder<RecipeTy>` frontend that memoizes or creates module-level recipe ops.
- Important symbols:
  - `OpenACCRecipeBuilderBase` owns the low-level region-building helpers.
  - `OpenACCRecipeBuilder<RecipeTy>::getOrCreateRecipe` is the main entry point; it looks up an existing symbol in the module or emits a new recipe op.
  - `getRecipeName` encodes recipe kind, optional bounds count, and mangled canonical base type into a stable symbol name.
- Dependencies: `CIRGenFunction`, `CIRGenCXXABI`, Clang AST/OpenACC enums, MLIR OpenACC recipe ops, and `OpenACCReductionRecipe::CombinerRecipe`.
- Integration role: centralizes recipe symbol construction and ensures identical recipes are reused instead of duplicated across uses.
- Risks:
  - Template logic currently only recognizes `PrivateRecipeOp`, `FirstprivateRecipeOp`, and `ReductionRecipeOp`; new recipe kinds require explicit extension.
  - Destroy regions are only emitted when `origType.isDestructedType()`, so lifecycle correctness depends on Clang type classification.
- Study notes: the header captures the control flow more clearly than the `.cpp`: private and reduction both emit init, firstprivate emits init without init-expr plus a copy region, reductions also emit combiner.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenMPClause.cpp`
- Purpose: lowers a small subset of OpenMP clauses onto MLIR OpenMP ops.
- Important symbols:
  - `OpenMPClauseCIREmitter<OpTy>` is a `ConstOMPClauseVisitor`.
  - `VisitOMPProcBindClause` is the only implemented clause visitor here; for `mlir::omp::ParallelOp` it maps Clang proc-bind enums to MLIR clause enums.
  - `CIRGenFunction::emitOpenMPClauses` sets insertion on the target op and dispatches the visitor.
- Dependencies: Clang OpenMP AST clause classes, `CIRGenFunction`, MLIR OpenMP dialect.
- Integration role: clause attachment layer used by directive emitters such as `emitOMPParallelDirective`.
- Risks:
  - Anything other than `proc_bind` falls back to `errorNYI`.
  - Even `proc_bind` is only supported for `ParallelOp`; other directive kinds explicitly reject it.
- Study notes: this file is intentionally narrow. The explicit template instantiation at the end shows current supported op coverage is only `mlir::omp::ParallelOp`.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenMPRuntime.cpp`
- Purpose: implements CIR-side OpenMP target-device emission policy and `omp.declare_target` attachment.
- Important symbols:
  - `convertDeviceType` and `convertCaptureClause` map Clang declare-target attrs to MLIR OpenMP interface enums.
  - `isAssumedToBeNotEmitted` suppresses host/nohost mismatches based on current device compilation mode.
  - `containsTargetRegion` recursively scans statements for target execution directives.
  - `emitTargetFunctions`, `emitTargetGlobalVariable`, `emitTargetGlobal`, `markAsGlobalTarget` decide whether globals/functions should be emitted or skipped.
  - `emitDeclareTargetFunction` sets `DeclareTargetInterface` attributes on emitted `cir.func`.
- Dependencies: `CIRGenModule`, Clang OpenMP AST attrs/directives, MLIR OpenMP dialect/interfaces, `cir::FuncOp`.
- Integration role: enforces device-side emission filtering before function/global lowering and decorates CIR functions with OpenMP target metadata.
- Risks:
  - Several behaviors are NYI: indirect declare target, link-clause globals, unified shared memory deferral.
  - `containsTargetRegion` is a recursive tree walk; correctness of device emission for host functions depends on this heuristic.
  - `alreadyEmittedTargetDecls` is stateful and affects transitive emission decisions.
- Study notes: the return convention is inverted from ordinary “should emit” APIs: many methods return `true` when the decl should be skipped.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenMPRuntime.h`
- Purpose: declares `CIRGenOpenMPRuntime`, the small runtime-policy helper owned by `CIRGenModule`.
- Important symbols:
  - `alreadyEmittedTargetDecls` tracks device-force-emitted declarations.
  - Public entrypoints are `emitTargetGlobal`, `markAsGlobalTarget`, and `emitDeclareTargetFunction`.
- Dependencies: Clang OpenMP AST decl/stmt headers, `cir::FuncOp`, LLVM `DenseSet`.
- Integration role: separates OpenMP device emission policy from generic CIR module/type lowering.
- Risks:
  - Comments indicate skip/emit polarity is easy to misread.
  - API is function/global specific and not obviously extensible to more nuanced OpenMP runtime features without expanding the state machine.
- Study notes: read together with the `.cpp`; the header alone mainly exposes the state carried between emission decisions.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenPointerAuth.cpp`
- Purpose: stub implementation for pointer-authentication-aware address normalization.
- Important symbols:
  - `CIRGenFunction::getAsNaturalAddressOf` currently asserts pointer authentication is unsupported and returns the input `Address` unchanged.
- Dependencies: `CIRGenFunction`, `cir::MissingFeatures`.
- Integration role: placeholder hook for targets/platforms where “natural” pointers may differ from authenticated pointers.
- Risks:
  - Any future enablement of pointer authentication will require real logic here; current behavior is deliberately nonfunctional under that feature.
- Study notes: this file is minimal but semantically important because it marks an unsupported target feature boundary.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenRecordLayout.h`
- Purpose: defines CIR record-layout metadata structures used after AST-to-CIR record lowering.
- Important symbols:
  - `CIRGenBitFieldInfo` stores bitfield access metadata: bit offset/size, storage size/type/offset, and AAPCS volatile variants.
  - `CIRGenRecordLayout` stores complete/base-subobject `cir.record` types, field index maps, base maps, bitfield maps, and zero-initializability flags.
  - Accessors like `getCIRFieldNo`, `getNonVirtualBaseCIRFieldNo`, and `getBitFieldInfo` are the main consumers’ interface.
- Dependencies: Clang AST decls, `clang::CharUnits`, CIR types, LLVM containers.
- Integration role: this is the persistent ABI/layout description consumed by later codegen, especially member access, zero-init decisions, and base-subobject lowering.
- Risks:
  - Bitfield metadata is compact and target-sensitive; any mismatch between builder and consumer interpretation will miscompile accesses.
  - `getCIRFieldNo`/`getBitFieldInfo` assert aggressively on missing entries.
- Study notes: the header comments are unusually valuable; they explain the intended CIR representation of packed bitfields and how `cir.get_bitfield` / `cir.set_bitfield` are expected to use the metadata.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenRecordLayoutBuilder.cpp`
- Purpose: computes `CIRGenRecordLayout` from Clang `ASTRecordLayout`, including fields, bases, padding, packedness, union storage, and volatile bitfield rules.
- Important symbols:
  - Internal `CIRRecordLowering` accumulates `MemberInfo` records, then emits final `fieldTypes`, maps, and flags.
  - `accumulateFields`, `accumulateBitFields`, `accumulateBases`, `accumulateVBases`, `accumulateVPtrs` gather layout pieces.
  - `determinePacked`, `insertPadding`, `calculateZeroInit`, `computeVolatileBitfields`, `lowerUnion`, `fillOutputFields` finalize representation.
  - `CIRGenTypes::computeRecordLayout` drives complete-object and optional base-subobject layout creation, then emits module-level `cir.record_layouts` metadata.
- Dependencies: `CIRGenTypes`, `CIRGenModule`, AST record layout APIs, CIR attrs/types/data layout, target ABI queries.
- Integration role: this is the main ABI-sensitive record lowering engine for CIR; many other subsystems depend on the resulting field index maps and bitfield descriptors being stable.
- Risks:
  - Many target/ABI corners are handled manually: Microsoft discrete bitfields, AAPCS volatile bitfields, overlapping virtual bases, packed/nonpacked agreement.
  - Multiple NYI exits remain, including some bitfield storage cases, cheap unaligned access handling, `hasOwnVBPtr`, and assorted missing features.
  - Base-subobject and complete-object layouts must keep field numbering compatible; the code asserts this but bugs here would be severe.
- Study notes: the best reading order is `lower()` -> accumulation helpers -> `determinePacked`/`insertPadding` -> `fillOutputFields`, then `computeRecordLayout` for how the lowering object is consumed.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenStmt.cpp`
- Purpose: central statement dispatcher for CIR generation, including generic control flow, labels/gotos, scopes, switch lowering, and routing to OpenACC/OpenMP emitters.
- Important symbols:
  - `emitStmt` is the main dispatch over `StmtClass`.
  - `emitSimpleStmt` handles simple/control transfer statements early.
  - `emitCompoundStmt`, `emitCompoundStmtWithoutScope`, `emitAttributedStmt` manage lexical/symbol scopes.
  - Control-flow builders: `emitIfStmt`, `emitForStmt`, `emitWhileStmt`, `emitDoStmt`, `emitSwitchStmt`, plus helpers for switch case normalization.
  - `emitReturnStmt` and `emitReturnOfRValue` lower return-slot semantics.
  - `terminateStructuredRegionBody` patches missing yields in region-based CIR constructs.
- Dependencies: `CIRGenBuilder`, `CIRGenFunction`, many Clang AST stmt classes, CIR ops, OpenACC/OpenMP stmt emitters.
- Integration role: this is the top-level AST statement lowering hub for the CIR backend.
- Risks:
  - Large switch tables mean coverage is broad but uneven; many stmt kinds still route to `errorNYI`.
  - Return lowering still uses store-to-alloca then reload; comments note this redundancy is expected for now.
  - Structured-region cleanup relies on later CFG flattening/canonicalization instead of classic IR branching-through-cleanups behavior.
- Study notes: for control flow, the pattern is usually `cir::ScopeOp` + builder lambda + `terminateStructuredRegionBody`. For OpenACC/OpenMP, this file mainly shows where those directive-specific emitters plug into generic stmt lowering.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenStmtOpenACC.cpp`
- Purpose: lowers OpenACC directive AST nodes into MLIR OpenACC ops and regions, including compute/data constructs, wait/cache, and atomic forms.
- Important symbols:
  - `emitOpenACCOpAssociatedStmt` and `emitOpenACCOpCombinedConstruct` are generic helpers for region-bearing directives.
  - `emitOpenACCComputeConstruct`, `emitOpenACCDataConstruct`, `emitOpenACCCombinedConstruct`, `emitOpenACCLoopConstruct` callers select specific ops/terminators.
  - `emitOpenACCWaitConstruct` materializes devnum/queue operands with explicit integer casts.
  - `emitOpenACCCacheConstruct` appends `acc.cache` operands onto the currently active loop if one exists.
  - Atomic helpers `emitAtomicRead`, `emitAtomicWrite`, `emitAtomicUpdate`; `emitOpenACCAtomicConstruct` assembles read/write/update/capture forms.
- Dependencies: `CIRGenBuilder`, `CIRGenFunction`, Clang OpenACC AST clauses/statements, MLIR OpenACC dialect, generic stmt emission.
- Integration role: directive-level lowering layer from Clang OpenACC AST into region-based MLIR OpenACC operations.
- Risks:
  - `cache` outside an active `acc.loop` becomes a silent no-op by design.
  - Atomic update lowering uses a temporary alloca plus AST statement re-emission inside the update region; correctness depends on decl remapping around `X`.
  - Combined constructs rely on later clause emission to wire compute and loop pieces consistently.
- Study notes: the file is split between generic directive helpers and the more bespoke atomic lowering. The atomic-capture path is the most specialized code here.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenStmtOpenACCLoop.cpp`
- Purpose: emits standalone `acc.loop` constructs and applies default OpenACC loop parallelism semantics.
- Important symbols:
  - `updateLoopOpParallelism` applies default `independent`, `auto`, or `seq` flags based on parent directive kind unless explicit parallelism already exists.
  - `emitOpenACCLoopConstruct` creates `mlir::acc::LoopOp`, emits clauses, applies default parallelism, and lowers the nested loop statement.
- Dependencies: `CIRGenBuilder`, `CIRGenFunction`, Clang OpenACC stmt AST, MLIR OpenACC dialect.
- Integration role: specializes loop lowering for OpenACC semantics, especially the fallback parallelism rules that depend on the enclosing compute directive.
- Risks:
  - Comments admit the loop tripcount/bounds extraction story is incomplete; current code emits the loop body/clauses but not the deeper semantic analysis described in comments.
  - Parent directive kind must be valid; invalid/default cases are `llvm_unreachable`.
- Study notes: most of the file is design commentary about future loop analysis. The executable logic is small and mainly about loop op creation plus default parallelism.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenStmtOpenMP.cpp`
- Purpose: placeholder-heavy OpenMP directive lowering file, with real support only for a small subset.
- Important symbols:
  - Implemented:
    - `emitOMPParallelDirective` creates `mlir::omp::ParallelOp`, emits clauses, and lowers the captured body.
    - `emitOMPBarrierDirective` emits `mlir::omp::BarrierOp`.
  - Nearly every other `emitOMP*Directive` reports `errorNYI`.
- Dependencies: `CIRGenBuilder`, `CIRGenFunction`, MLIR OpenMP dialect, Clang OpenMP stmt AST, clause emission from `CIRGenOpenMPClause.cpp`.
- Integration role: directive dispatcher target for `CIRGenStmt.cpp` when it encounters OpenMP statements.
- Risks:
  - OpenMP coverage is very incomplete despite the broad switch coverage in `emitStmt`.
  - `emitOMPParallelDirective` explicitly rejects cancel/task-reduction support.
  - The code depends on captured-statement semantics and assumes special handling instead of generic captured-stmt lowering.
- Study notes: current practical OpenMP support in this subset is “parallel with limited clauses” plus barrier; everything else is scaffolding.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenTypeCache.h`
- Purpose: defines `CIRGenTypeCache`, a bundle of frequently used primitive CIR/MLIR types and size/alignment facts copied into `CIRGenFunction`.
- Important symbols:
  - Cached scalar types: signed/unsigned ints, float formats, `voidTy`, `uCharTy`.
  - Pointer-related entries: `voidPtrTy`, `uInt8PtrTy`, `allocaInt8PtrTy`, generic pointer/size alignments, `cirAllocaAddressSpace`.
  - Utility accessors return `CharUnits` for size/align and expose the alloca address space.
- Dependencies: CIR types, MLIR ptr memory-space interface, Clang `CharUnits` and address-space enums.
- Integration role: avoids repeated recomputation/querying of target- and dialect-specific primitive type objects during codegen.
- Risks:
  - Uses unions for aliasing `uIntPtrTy`/`sizeTy` and pointer size/alignment fields; initialization discipline matters.
- Study notes: this is state-only infrastructure. The interesting behavior lives in whoever populates the cache, not in this header.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenTypes.cpp`
- Purpose: implements AST-to-CIR type lowering, record conversion/deferred layout, function signature arrangement, zero-initializability queries, and target address-space selection.
- Important symbols:
  - `convertType` is the main type-class switch for Clang types to CIR/MLIR types.
  - `convertTypeForMem` adapts memory representation lowering.
  - `convertRecordDeclType` manages incomplete record creation, recursion safety, deferred records, and final layout installation.
  - `getRecordTypeName` builds stable CIR record names.
  - Safety helpers `isSafeToConvert(...)` prevent recursive layout explosions and use `safeToConvertCache`.
  - `convertFunctionTypeInternal`, `isFuncTypeConvertible`, `arrangeCIRFunctionInfo`, `arrangeGlobalDeclaration` handle function typing/ABI-facing metadata objects.
  - `updateCompletedType` backfills previously seen incomplete tags.
- Dependencies: `CIRGenModule`, `CIRGenBuilder`, `CIRGenCXXABI`, `CIRGenFunctionInfo`, `CIRGenRecordLayout`, Clang AST/type system, target info, CIR dialect types.
- Integration role: foundational type-lowering service used by essentially every other CIR codegen component.
- Risks:
  - Unsupported types often degrade to `errorNYI` plus placeholder integer types; this keeps code moving but can mask missing coverage.
  - Record conversion depends on correct deferred-layout and recursion-safety bookkeeping; bugs there would affect many unrelated features.
  - Function-type comments note CIR defers ABI lowering later than classic codegen, so consumers must not assume classic LLVM-CodeGen behavior.
- Study notes: read `convertType` for coverage and `convertRecordDeclType` for lifecycle. The record path is more sophisticated than the scalar path because it supports opaque first-use then completion.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenTypes.h`
- Purpose: declares `CIRGenTypes`, the shared stateful type-lowering service for CIR codegen.
- Important symbols:
  - Caches/maps: `typeCache`, `recordDeclTypes`, `cirGenRecordLayouts`, `functionInfos`, `recordsBeingLaidOut`, `deferredRecords`, `safeToConvertCache`.
  - Main APIs: `convertType`, `convertTypeForMem`, `convertRecordDeclType`, `computeRecordLayout`, `getCIRGenRecordLayout`, `updateCompletedType`.
  - ABI/signature APIs: `arrange*` family, `getFunctionType`, `getTargetAddressSpace`, `isZeroInitializable`.
- Dependencies: ABI info, function-info and record-layout classes, Clang AST/type declarations, CIR types, LLVM dense set/small ptr set.
- Integration role: central cross-module service object coordinating type uniqueness, record layout completion, and function signature canonicalization.
- Risks:
  - The class mixes pure caches with mutable layout-state machines; callers must respect that record conversion can trigger recursive side effects.
  - The safe-to-convert cache validity depends on `recordsBeingLaidOut` and is explicitly cleared on state changes.
- Study notes: the header documents the three distinct “arrangement” families for function handling. That distinction matters when reading callers that choose between declaration typing, abstract function typing, and call-site typing.
