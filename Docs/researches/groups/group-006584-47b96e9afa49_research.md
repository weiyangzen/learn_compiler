## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVNonSemanticDebugHandler.cpp`
- Purpose: emits `NonSemantic.Shader.DebugInfo.100` instructions directly from the SPIR-V `AsmPrinter` path instead of a separate MIR pass, with explicit control over SPIR-V section placement.
- Important symbols: `beginModule()` collects compile units, DWARF version, and referenced `DIBasicType`/pointer `DIDerivedType`; `prepareModuleOutput()` enables `SPV_KHR_non_semantic_info` and reserves the ext-inst import ID; `emitNonSemanticDebugStrings()` emits `OpString`; `emitNonSemanticGlobalDebugInfo()` emits `DebugSource`, `DebugCompilationUnit`, `DebugTypeBasic`, and `DebugTypePointer`.
- Dependencies: uses `DebugHandlerBase`, `SPIRV::ModuleAnalysisInfo`, `SPIRVSubtarget`, `addressSpaceToStorageClass`, DWARF metadata classes, and MC-layer emission (`MCInst`, `MCStreamer`).
- Integration role: this is tightly coupled to `SPIRVAsmPrinter` section ordering. Comments call out that strings must be emitted in SPIR-V section 7 and ext-inst debug records in section 10, so callers must invoke methods in the documented sequence.
- Risks: output correctness depends on prior `prepareModuleOutput()` and `emitNonSemanticDebugStrings()` calls; pointer debug emission is intentionally partial, skipping pointers without DWARF address space and using `DebugInfoNone` for non-basic pointee types, with a known validator issue for void pointers.
- Study notes: constant reuse is handled by `I32ConstantCache`; type discovery only scans debug variable records reachable from instructions, so unreferenced debug types are not emitted.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVNonSemanticDebugHandler.h`
- Purpose: declares the `DebugHandlerBase` subclass responsible for SPIR-V non-semantic debug emission and documents the intended `AsmPrinter` call sequence.
- Important symbols: `CompileUnitInfo`, `CompileUnits`, `BasicTypes`, `PointerTypes`, `I32ConstantCache`, `FileStringRegs`, `BasicTypeNameRegs`, and the public entry points `beginModule`, `emitNonSemanticDebugStrings`, `prepareModuleOutput`, `emitNonSemanticGlobalDebugInfo`.
- Dependencies: includes SPIR-V base info, module analysis, LLVM debug metadata, MC types, and relies on `SPIRVSubtarget`/`AsmPrinter`.
- Integration role: the header is explicit that module-level emission is driven externally from `SPIRVAsmPrinter::outputModuleSections()` and `outputDebugSourceAndStrings()`, not through normal `endModule()` callbacks.
- Risks: `beginInstruction`/`endInstruction` are overridden as no-ops because `DebugHandlerBase` captured a null `MMI` at construction time; this is a deliberate workaround that future per-function debug support must preserve or replace carefully.
- Study notes: comments are important here because they explain the architectural replacement of the older machine pass approach and the remaining TODO around `DebugFunction`/`DebugFunctionDefinition`.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPassRegistry.def`
- Purpose: X-macro registry listing SPIR-V backend passes and analyses for consumers that define `MODULE_PASS`, `FUNCTION_PASS`, or `FUNCTION_ANALYSIS`.
- Important symbols/configuration: module passes include `spirv-prepare-functions`, `spirv-prepare-globals`, `spirv-pushconstant-access`, and `spirv-emit-intrinsics`; function passes include `spirv-regularizer` and `spirv-structurizer`; one function analysis entry is `spirv-convergence-region`.
- Dependencies: each registry entry references factory expressions or constructors defined elsewhere, some requiring `SPIRVTargetMachine`.
- Integration role: this file centralizes pass availability/order hooks without include guards so it can be re-included under different macro definitions.
- Risks: signatures in the macro invocations must stay aligned with pass constructors; the explicit `static_cast<const SPIRVTargetMachine *>(this)` means inclusion context matters.
- Study notes: useful for mapping which files in this subset participate in the pass pipeline and whether they are module or function scoped.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPostLegalizer.cpp`
- Purpose: repairs SPIR-V type information after legalization by inferring missing SPIR-V types on new generic MIR instructions and inserting `ASSIGN_TYPE` pseudos needed for later type folding.
- Important symbols: `deduceResultTypeFromOperands`, `deduceTypeFromUses`, `deduceGEPType`, `deduceAndAssignTypeForGUnmerge`, `registerSpirvTypeForNewInstructions`, `ensureAssignTypeForTypeFolding`, and the pass entry `SPIRVPostLegalizer::runOnMachineFunction`.
- Dependencies: depends on `SPIRVGlobalRegistry`, `MachineIRBuilder`, GlobalISel generic opcodes, and two helpers declared `extern` from `SPIRVPreLegalizer.cpp`: `updateRegType` and `processInstr`.
- Integration role: runs after legalization to catch instructions inserted by legalization that bypassed pre-legalizer typing; also ensures auto-folded SPIR-V instructions have a nearby `ASSIGN_TYPE`.
- Risks: type inference is heuristic and use-driven; fallback assigns integer/vector-of-integer types when inference fails, which can mask upstream typing bugs. `G_LOAD`/`G_STORE` pointer deduction hardcodes `StorageClass::Function` in one path.
- Study notes: the worklist loop converges when no more instructions can be typed from current information. `G_UNMERGE_VALUES` is special-cased because it has multiple defs.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPreLegalizer.cpp`
- Purpose: performs major MIR preparation before legalization: assign SPIR-V types to registers, normalize special intrinsics, manage tracked constants, adjust illegal integer widths, lower helper intrinsics, and clean CFG artifacts.
- Important symbols: `addConstantsToTrack`, `generateAssignInstrs`, `propagateSPIRVType`, `updateRegType`, `processInstr`, `insertBitcasts`, `lowerBitcasts`, `insertInlineAsm`, `insertSpirvDecorations`, `processBlockAddr`, `removeImplicitFallthroughs`, and `SPIRVPreLegalizer::runOnMachineFunction`.
- Dependencies: extensive use of `SPIRVGlobalRegistry`, `SPIRVSubtarget`, `SPIRVUtils`, GlobalISel MIR, LLVM SPIR-V intrinsics, and helper builders like `buildOpName`, `buildOpDecorate`, `addressSpaceToStorageClass`.
- Integration role: this is a central lowering/normalization pass between IR translation and legalizer. It converts backend-specific service intrinsics into typed MIR patterns the rest of the backend expects.
- Risks: a lot of correctness depends on registry consistency and careful erasure order. Nonstandard integer widths are widened unless certain extensions are enabled, with special `G_TRUNC` masking logic to preserve semantics; mistakes here would silently corrupt values.
- Risks: inline asm lowering requires `SPV_INTEL_inline_assembly` and rewrites paired intrinsic/`INLINEASM` instructions together; ordering assumptions are explicit.
- Study notes: `updateRegType` and `processInstr` are shared utilities consumed by post-legalizer. This file also contains many cases where helper intrinsics are erased after metadata or typing side effects are transferred elsewhere.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPreLegalizerCombiner.cpp`
- Purpose: pre-legalizer GlobalISel combiner pass wrapper for SPIR-V, running generated combiner rules plus `SPIRVCombinerHelper` logic before legalization.
- Important symbols: `SPIRVPreLegalizerCombinerImpl`, generated includes from `SPIRVGenPreLegalizeGICombiner.inc`, `RuleConfig`, and `runOnMachineFunction`.
- Dependencies: `Combiner`, `CombinerInfo`, `GISelValueTracking`, `MachineDominatorTree`, `LegalizerInfo`, and SPIR-V-specific combiner helper code.
- Integration role: this pass is optimization/cleanup before legalization; it explicitly allows illegal ops and disables iterative fixed-point combining to limit compile-time.
- Risks: behavior is partly tablegen-generated and controlled by command-line rule selection. Since `EnableFullDCE` is false, dead instructions may survive for later passes intentionally.
- Study notes: analysis usage preserves CFG, GISel value tracking, and dominator tree, which is a clue that combines are expected to be local and structural rather than CFG-mutating.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPrepareFunctions.cpp`
- Purpose: module pass that mutates function signatures/calls, substitutes unsupported LLVM intrinsics, and records metadata needed to reconstruct SPIR-V-friendly typing after IR-level transformations.
- Important symbols: `SPIRVPrepareFunctionsImpl::runOnModule`, `substituteIntrinsicCalls`, `removeAggregateTypesFromSignature`, `removeAggregateTypesFromCalls`, `substituteAbortKHRCalls`, `terminateBlocksAfterTrap`, metadata helpers like `addFunctionTypeMutation`, and intrinsic lowerers such as `lowerPtrAnnotation`, `lowerFunnelShifts`, `lowerExpectAssume`.
- Dependencies: `SPIRVTargetMachine`, `SPIRVSubtarget`, `SPIRVGlobalRegistry`, LLVM IR cloning/lowering utilities, `LowerMemIntrinsics`, `IntrinsicLowering`, regex parsing for annotations, and SPIR-V builtins/intrinsics.
- Integration role: runs before IRTranslator. It ensures aggregate returns/args do not reach GlobalISel unchanged, converts some LLVM intrinsics into helper functions or SPIR-V intrinsics, and resolves environment from module metadata early.
- Risks: function/callsite mutation relies on named metadata (`spv.cloned_funcs`, `spv.mutated_callsites`) to preserve original type intent; downstream consumers must honor that metadata. Unknown intrinsic lowering is gated by AMD vendor or command-line prefix allowlist.
- Risks: `__spirv_AbortKHR` and trap handling intentionally rewrite CFG to `unreachable` because emitted SPIR-V abort ops are terminators; this can drop following IR-side cleanup instructions by design.
- Study notes: this file is the main bridge between source-level LLVM IR conventions and what the SPIR-V backend can legally represent.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPrepareFunctions.h`
- Purpose: declares the new-pass-manager wrapper `SPIRVPrepareFunctions`.
- Important symbols: small wrapper class holding a `const SPIRVTargetMachine &` and exposing `run(Module &, ModuleAnalysisManager &)`.
- Dependencies: only `PassManager.h` plus forward declaration of `SPIRVTargetMachine`.
- Integration role: new PM entry point corresponding to the larger legacy implementation in the `.cpp`.
- Risks: no logic here; correctness follows the implementation file.
- Study notes: useful mostly as pass API surface, not for backend behavior details.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPrepareGlobals.cpp`
- Purpose: module pass for global-level SPIR-V cleanup, mainly replacing supported aliases with aliasees and assigning stable specialization constant IDs for AMD feature predicates.
- Important symbols: `tryReplaceAliasWithAliasee`, `tryAssignPredicateSpecConstIDs`, `SPIRVPrepareGlobalsImpl::runOnModule`.
- Dependencies: LLVM `GlobalAlias`, `CallInst`, module triple inspection, SPIR-V intrinsic `spv_named_boolean_spec_constant`, and string helpers.
- Integration role: normalizes module globals before deeper lowering. For AMD triples it also synthesizes a global string `llvm.amdgcn.feature.predicate.ids` encoding predicate-to-ID mappings for consumption later.
- Risks: alias replacement is deliberately conservative, skipping interposable aliases or aliasees. AMD predicate IDs are only assigned when placeholder ID is `UINT32_MAX`, so frontend/backend contract matters.
- Study notes: this pass is narrowly scoped but ABI-relevant because specialization constant IDs and alias materialization affect externally visible SPIR-V symbols.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPrepareGlobals.h`
- Purpose: declares the new-pass-manager wrapper `SPIRVPrepareGlobals`.
- Important symbols: single `run(Module &, ModuleAnalysisManager &)` method.
- Dependencies: only LLVM pass manager headers.
- Integration role: new PM façade for the module global preparation logic.
- Risks: none in the declaration itself.
- Study notes: mirrors the simple structure of the `.cpp`; behavior lives entirely there.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPushConstantAccess.cpp`
- Purpose: rewrites push-constant globals so accesses go through a custom SPIR-V intrinsic and a target extension type, allowing later lowering to proper push-constant layout and `OpAccessChain`.
- Important symbols: `replacePushConstantAccesses`, creation of target ext type `"spirv.PushConstant"`, intrinsic `spv_pushconstant_getpointer`, and registry call `GR->buildAssignPtr`.
- Dependencies: `SPIRVGlobalRegistry`, SPIR-V storage-class/address-space helpers, HLSL cbuffer support headers, LLVM `convertUsersOfConstantsToInstructions`, and SPIR-V intrinsics.
- Integration role: module-level canonicalization before lower phases see push-constant globals. It replaces the original `GlobalVariable` with a new typed global in the same address space and rewrites all uses.
- Risks: users are converted from constant users to instructions up front, so this intentionally mutates IR shape broadly. Correctness depends on later code understanding the `"spirv.PushConstant"` target extension type.
- Study notes: this pass is small but highly specialized; it exists to preserve layout-sensitive information that ordinary pointer typing would lose.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPushConstantAccess.h`
- Purpose: declares the new-PM `SPIRVPushConstantAccess` pass and stores a `SPIRVTargetMachine` reference.
- Important symbols: constructor taking `const SPIRVTargetMachine &`, `run(Module &, ModuleAnalysisManager &)`.
- Dependencies: `SPIRVTargetMachine.h` and LLVM pass manager.
- Integration role: lightweight API surface for the push-constant access rewrite pass.
- Risks: none in the header.
- Study notes: consistent with other SPIR-V module-pass wrappers in this subset.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegisterBankInfo.cpp`
- Purpose: defines SPIR-V register-bank selection behavior for GlobalISel.
- Important symbols: `getRegBankFromRegClass` maps `TYPERegClassID` to `TYPERegBank`; everything else maps to `IDRegBank`.
- Dependencies: generated register info/bank includes and `TargetRegisterClass`.
- Integration role: even though register bank selection is disabled, the backend still needs distinct banks so generated selection patterns and regclass checks behave correctly.
- Risks: the logic is intentionally minimal; if more register classes need distinct bank treatment later, this default-to-`IDRegBank` mapping may become too coarse.
- Study notes: comments explain the non-obvious reason this exists despite disabled RegBankSelect.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegisterBankInfo.h`
- Purpose: declares the generated base register-bank info class and the final SPIR-V override class.
- Important symbols: `SPIRVGenRegisterBankInfo`, `SPIRVRegisterBankInfo`, and the override of `getRegBankFromRegClass`.
- Dependencies: LLVM `RegisterBankInfo` plus generated `SPIRVGenRegisterBank.inc`.
- Integration role: type declaration support for the `.cpp` mapping logic and subtarget-owned `RegisterBankInfo`.
- Risks: none here beyond generated-code coupling.
- Study notes: the design is standard LLVM target boilerplate with one target-specific override.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegisterBanks.td`
- Purpose: tablegen source defining the SPIR-V register banks.
- Important symbols/configuration: `TYPERegBank` for `[TYPE]` and `IDRegBank` for `[ID]`.
- Dependencies: consumed by tablegen to produce `SPIRVGenRegisterBank.inc`.
- Integration role: underpins the bank separation used by instruction selection and `SPIRVRegisterBankInfo`.
- Risks: comment notes bank distinction is required even with register-bank selection disabled, so collapsing these would break selector regclass checks.
- Study notes: this is intentionally tiny because the backend models IDs/types rather than a real hardware bank topology.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegisterInfo.cpp`
- Purpose: implements the target register info for SPIR-V’s pseudo-register model.
- Important symbols: constructor initializes base with `SPIRV::ID0`; `getReservedRegs` reserves nothing; `getCalleeSavedRegs` returns only the zero terminator entry.
- Dependencies: generated register info and `MachineFunction`.
- Integration role: reflects that SPIR-V is not a physical-register architecture in the usual backend sense.
- Risks: the “reserve nothing / no callee-saved regs” model is only valid because later lowering targets IDs, not hardware allocation.
- Study notes: extremely small implementation; most behavior is effectively “not applicable” for SPIR-V.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegisterInfo.h`
- Purpose: declares `SPIRVRegisterInfo` and trivial frame-related overrides.
- Important symbols: `eliminateFrameIndex` always `false`, `getFrameRegister` returns `0`, plus overrides for callee-saved and reserved regs.
- Dependencies: LLVM `TargetRegisterInfo` and generated register-info declarations.
- Integration role: API surface used by `SPIRVInstrInfo`/subtarget.
- Risks: frame-related stubs emphasize that ordinary stack-frame register mechanics are mostly irrelevant here; any future frame-index use would need real implementation.
- Study notes: worth pairing with the `.td` file to understand the register classes exposed.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegisterInfo.td`
- Purpose: tablegen definition of SPIR-V register classes and pointer/vector value types used by the backend.
- Important symbols/configuration: pointer value type `p64`, vector pointer type `v2p64`, register classes `TYPE`, `iID`, `fID`, `pID`, `viID`, `vfID`, `vpID`, aggregate `ID`, and mixed `ANY`.
- Dependencies: tablegen base classes like `PtrValueType`, `Register`, `RegisterClass`, `VTVec`.
- Integration role: establishes the backend’s typed-register abstraction. `ANY` exists because some SPIR-V ops like `OpName` can reference both type IDs and value IDs.
- Risks: many classes are modeled with LLVM value types like `i64`/`p64` regardless of actual SPIR-V type richness; later registry/type metadata is therefore essential for semantic correctness.
- Study notes: comments clarify that this is not a hardware register file, but a vehicle for instruction selection/pattern matching.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegularizer.cpp`
- Purpose: regularizes LLVM IR before deeper SPIR-V lowering by eliminating constant expressions and rewriting problematic `i1` comparisons into logical operations.
- Important symbols: `runLowerConstExpr`, `runLowerI1Comparisons`, `runImpl`, and the legacy/new PM pass wrappers.
- Dependencies: LLVM IR builders, instruction iteration, constant APIs, and standard pass manager support.
- Integration role: prepares LLVM IR for the SPIR-V backend’s restrictions, especially the lack of constant-expression support and boolean operation constraints.
- Risks: constant-expression lowering inserts instructions into entry blocks or before users and assumes function-local replacement only; comments note no CSE cleanup is done. The pass always returns modified/preserved-none behavior via `runImpl(F)`.
- Study notes: the `i1` comparison lowering only targets a subset of predicates (`UGT`..`SLE`) and rewrites them with boolean algebra, which is a backend legality workaround rather than an optimization.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegularizer.h`
- Purpose: declares the new-PM wrapper `SPIRVRegularizer`.
- Important symbols: `run(Function &, FunctionAnalysisManager &)`.
- Dependencies: LLVM `PassManager.h`.
- Integration role: modern pass-manager entry for the IR regularization logic.
- Risks: none in the declaration.
- Study notes: small API-only header.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVStructurizer.cpp`
- Purpose: structurizes LLVM IR CFG into SPIR-V-compatible structured control flow by adding/ordering merge constructs, splitting problematic edges/blocks, simplifying branches, and cleaning proxy blocks.
- Important symbols: many CFG helpers plus the `SPIRVStructurizer` pass methods `addMergeForLoops`, `addMergeForNodesWithMultiplePredecessors`, `splitBlocksWithMultipleHeaders`, `addMergeForDivergentBlocks`, `splitCriticalEdges`, `removeUselessBlocks`, `addHeaderToRemainingDivergentDAG`, `sortBlocks`, and `createOpSelectMerge`.
- Dependencies: convergence-region analysis, `LoopInfo`, dominator/postdominator trees, SPIR-V intrinsics `spv_loop_merge` and `spv_selection_merge`, CFG cloning/splitting utilities, and SPIR-V metadata helpers like loop control extraction.
- Integration role: this is the main structured-control-flow legalization pass for SPIR-V. It builds a notion of divergent constructs and rewrites CFG so exits obey SPIR-V merge/continue rules.
- Risks: this is algorithmically complex and heavily shape-dependent. Many helpers assume reducible CFG, no PHIs in some cleanup paths, or only certain terminator kinds; unsupported shapes hit assertions/`unreachable`.
- Risks: it creates synthetic blocks, allocas, and even unreachable merge blocks for infinite loops to satisfy SPIR-V validity, so source CFG readability degrades in favor of backend legality.
- Study notes: comments document the intended nine-step structurization pipeline and are essential for understanding why proxy blocks and extra headers appear.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVStructurizerWrapper.h`
- Purpose: declares the new-pass-manager wrapper around the legacy SPIR-V structurizer.
- Important symbols: `SPIRVStructurizerWrapper::run(Function &, FunctionAnalysisManager &)`.
- Dependencies: LLVM pass manager only.
- Integration role: allows new PM pipelines to invoke the legacy structurizer implementation indirectly.
- Risks: wrapper semantics depend on the legacy pass manager bridge in the `.cpp`.
- Study notes: the wrapper preserves CFG analyses when the legacy pass reports changes, matching the CFG-centric nature of structurization.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVSubtarget.cpp`
- Purpose: constructs and configures the SPIR-V subtarget, including version/environment selection, extension/ext-inst-set availability, and core GlobalISel components.
- Important symbols: constructor logic for `SPIRVVersion`, `OpenCLVersion`, default `Env`, default extensions by vendor, `addExtensionsToClOpt`, `canUseExtension`, `canUseExtInstSet`, `getPreferredInstructionSet`, `canDirectlyComparePointers`, `setEnv`, `resolveEnvFromModule`, `initAvailableExtensions`, `initAvailableExtInstSets`.
- Dependencies: `SPIRVGlobalRegistry`, `SPIRVLegalizerInfo`, `SPIRVRegisterBankInfo`, target machine, command-line options (`translator-compatibility-mode`, `spirv-ext`), and target triple parsing.
- Integration role: central backend configuration object used throughout the passes above. It owns the global registry, call lowering, inline asm lowering, legalizer, register bank info, and instruction selector.
- Risks: environment resolution is stateful and can fatal-error if reset inconsistently. `resolveEnvFromModule` also resets `SPIRVGlobalRegistry` from module data layout, so code holding stale registry assumptions would break.
- Risks: extension availability is filtered through valid-extensions-by-triple, and some behavior changes with vendor defaults or compatibility mode, so backend legality is highly configuration-sensitive.
- Study notes: this file explains how shader vs kernel mode is determined from triple, `hlsl.shader` attributes, or `spirv.MemoryModel` metadata.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVSubtarget.h`
- Purpose: declares the SPIR-V subtarget API and owned backend components.
- Important symbols: environment enum `Kernel/Shader/Unknown`, version/accessor methods, extension/ext-inst-set queries, `resolveEnvFromModule`, `getSPIRVGlobalRegistry`, and GlobalISel component accessors (`getCallLowering`, `getRegBankInfo`, `getLegalizerInfo`, `getInstructionSelector`, `getInlineAsmLowering`).
- Dependencies: many SPIR-V backend headers (`CallLowering`, `FrameLowering`, `ISelLowering`, `InlineAsmLowering`, `InstrInfo`) plus LLVM target/subtarget headers.
- Integration role: defines the cross-cutting services consumed by nearly every file in this subset, especially passes that need registry, environment, or extension knowledge.
- Risks: `getBound()` delegates to the registry; callers rely on the registry being initialized/reset appropriately. `MaxLegalAddressSpace = 6` is a hardcoded backend limit worth tracking for address-space-sensitive work.
- Study notes: the header makes clear that SPIR-V backend typing is split between normal LLVM types and registry-managed SPIR-V types/extensions, which is a recurring theme across these files.
