## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXLowerAggrCopies.cpp`
Purpose: legacy `FunctionPass` that lowers large aggregate load-store copies and large/variable-size `llvm.mem*` intrinsics into explicit loops, avoiding problematic wide aggregate operations for NVPTX.

Key symbols/configuration: `NVPTXLowerAggrCopies`, `MaxAggrCopySize = 128`, `createMemCpyLoopKnownSize`, `expandMemCpyAsLoop`, `expandMemMoveAsLoop`, `expandMemSetAsLoop`. It preserves `StackProtector` and requires `TargetTransformInfoWrapperPass`.

Dependencies/integration: uses `DataLayout` for byte size, `TargetTransformInfo` for loop expansion helpers, and is scheduled in `NVPTXTargetMachine.cpp` just before instruction selection.

Risks: only handles aggregate copies in the narrow pattern `load` with one `store` user; unusual use graphs are ignored. The pass erases original instructions after expansion, so correctness relies on helper routines fully replacing semantics, including volatility/alignment.

Study notes: this is an IR canonicalization pass driven by NVPTX backend constraints, not a general optimizer.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXLowerAggrCopies.h`
Purpose: minimal declaration surface for the aggregate-copy lowering pass.

Key symbols/configuration: forward declares `llvm::FunctionPass` and exposes `FunctionPass *createLowerAggrCopies();`.

Dependencies/integration: included by `NVPTXTargetMachine.cpp` to inject the pass into the NVPTX pipeline.

Risks: none in isolation; the API is intentionally legacy-PM oriented.

Study notes: useful as the stable factory entry point for pass registration.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXLowerAlloca.cpp`
Purpose: rewrites `alloca` usage so stack objects are made visible as local-address-space memory, enabling `.local` PTX accesses after later address-space inference.

Key symbols/configuration: `NVPTXLowerAlloca`, `ADDRESS_SPACE_GENERIC`, `ADDRESS_SPACE_LOCAL`, inserted `AddrSpaceCastInst` pair, `createNVPTXLowerAllocaPass()`.

Dependencies/integration: depends on NVPTX address-space constants from `NVPTXBaseInfo.h`; relies on later `InferAddressSpaces` to fold the generic/local cast pattern. Scheduled in address-space inference flow from `NVPTXTargetMachine.cpp`.

Risks: intentionally updates only non-volatile `load`/`store` plus `GEP` and `bitcast` users; other uses remain untouched, which avoids bad casts but can leave less optimized IR. Assumes allocas only live in generic/local AS.

Study notes: this pass is about exposing target intent to later IR optimization, not directly changing memory semantics.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXLowerArgs.cpp`
Purpose: central NVPTX argument-lowering logic for kernel byval parameters and param-space handling, deciding when parameters stay in `.param`, when they are converted to generic/global pointers, and when they must be copied into local memory.

Key symbols/configuration: `NVPTXLowerArgsLegacyPass`, `ArgUseChecker`, `convertToParamAS`, `createNVVMInternalAddrspaceWrap`, `copyByValParam`, `lowerKernelByValParam`, `processFunction`, plus new-PM `NVPTXCopyByValArgsPass` and `NVPTXLowerArgsPass`. `hasCvtaParam()` gates the `nvvm.ptr.param.to.gen`-style path.

Dependencies/integration: depends on `TargetPassConfig` to access `NVPTXTargetMachine`, on `NVVMProperties`/`NVVMAttributes` for kernel/grid-constant detection, on pointer-use visitor analysis, and on subtarget PTX/SM capability checks. It is required for correctness and explicitly run just before address-space inference passes.

Risks: complex pointer-use classification is conservative; escaping or potentially mutating uses trigger expensive local copies. Reprocessing avoidance (`argIsProcessed`) depends on a single-use wrapper pattern. Conditional/phi/select use handling is special-cased and can block the direct-param optimization.

Study notes: this file embodies NVPTX’s nonstandard parameter ABI rules. The important mental split is kernel byval read-only fast path vs. generic-escape path vs. forced local-copy path.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXLowerUnreachable.cpp`
Purpose: works around PTX/`ptxas` CFG issues by inserting inline `exit;` before `unreachable` when `unreachable` will not already lower to `trap`.

Key symbols/configuration: `NVPTXLowerUnreachable`, constructor flags `TrapUnreachable` and `NoTrapAfterNoreturn`, `isLoweredToTrap`, inline asm `exit;`.

Dependencies/integration: mirrors `SelectionDAGBuilder::visitUnreachable()` logic, uses target options propagated from `NVPTXTargetMachine.cpp`, and is conditionally added only when `NVPTXSubtarget::hasPTXASUnreachableBug()` is true.

Risks: correctness depends on staying in sync with SelectionDAG unreachable lowering rules. It inserts inline asm calls, so any future PTX terminator modeling changes would need matching updates.

Study notes: this is a backend bug workaround, not a semantic transform. The long comment explains the divergent-CFG hazard it prevents.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXMCExpr.cpp`
Purpose: implements NVPTX-specific MC expression printing for floating literals and `generic(symbol)` wrappers in emitted PTX assembly.

Key symbols/configuration: `NVPTXFloatMCExpr::create/printImpl`, `NVPTXGenericMCSymbolRefExpr::create/printImpl`, `VariantKind` formatting prefixes `0x`, `0f`, `0d`, and APFloat conversion to half/bfloat/single/double.

Dependencies/integration: depends on MC layer classes (`MCContext`, `MCAsmInfo`, `MCSymbolRefExpr`) and is used by assembly emission/printing.

Risks: `format_hex_no_prefix(API.getZExtValue(), ...)` assumes bit widths that fit this extraction path for the supported formats here. Literal text format must exactly match PTX assembler expectations.

Study notes: the half/bfloat cases deliberately print as raw bit patterns because PTX lacks direct half-literal syntax.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXMCExpr.h`
Purpose: declares the two NVPTX target-expression node types used by the MC layer.

Key symbols/configuration: `NVPTXFloatMCExpr` with `VariantKind`, convenience creators for bf16/f16/f32/f64 constants, and `NVPTXGenericMCSymbolRefExpr` wrapper around `MCSymbolRefExpr`.

Dependencies/integration: subclasses `MCTargetExpr`; both override print/evaluation hooks and always return non-relocatable here.

Risks: `classof` checks only `MCExpr::Target`, so external code must know the concrete type before downcasting.

Study notes: this header is the type boundary between NVPTX asm syntax requirements and LLVM’s generic MC expression system.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXMachineFunctionInfo.h`
Purpose: per-`MachineFunction` NVPTX metadata holder for image-handle symbol mappings.

Key symbols/configuration: `NVPTXMachineFunctionInfo`, `ImageHandleList`, `getImageHandleSymbolIndex`, `checkImageHandleSymbol`, custom `clone`.

Dependencies/integration: created by `NVPTXTargetMachine::createMachineFunctionInfo()` and consumed by image-handle replacement logic.

Risks: symbol lookup is linear over `SmallVector`, fine for small counts but intentionally simple. Stored data is only string names, not richer symbol objects.

Study notes: the state exists to make image-handle replacement stable across machine-code processing.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXMarkKernelPtrsGlobal.cpp`
Purpose: marks pointers originating from kernel byval data or integer-to-pointer patterns as global-address-space pointers by inserting addrspacecast pairs, enabling later inference of `.global` accesses.

Key symbols/configuration: `markPointerAsAS`, `markPointerAsGlobal`, `handleIntToPtr`, `markKernelPtrsGlobal`, legacy and new-PM pass wrappers.

Dependencies/integration: uses `getUnderlyingObject`, kernel detection, and NVPTX address-space constants. It runs before `NVPTXLowerArgs` in the IR pipeline for CUDA.

Risks: transformation is intentionally narrow: only generic pointers are rewritten, and `inttoptr` is handled only when all uses are `IntToPtrInst`. The pass returns `true` for any kernel even if no effective change happened.

Study notes: this pass complements argument lowering by propagating more precise pointee space information out of byval aggregates.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXPassRegistry.def`
Purpose: declarative registry of NVPTX passes for pass-builder integration.

Key symbols/configuration: macro-driven entries for module passes (`generic-to-nvvm`, `nvptx-lower-ctor-dtor`, `nvvm-reflect`), function analyses (`nvptx-aa`), and function passes such as `nvptx-copy-byval-args`, `nvptx-lower-args`, `nvptx-mark-kernel-ptrs-global`, `nvptx-tag-invariant-loads`, `nvptx-ir-peephole`.

Dependencies/integration: included by `TargetPassRegistry.inc` machinery in `NVPTXTargetMachine::registerPassBuilderCallbacks`.

Risks: ordering here affects pipeline availability, not scheduling. Macro name conventions must match the consumer include site.

Study notes: this file is the new-PM registration index, distinct from legacy `initialize...Pass` registration in `LLVMInitializeNVPTXTarget()`.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXPeephole.cpp`
Purpose: machine-level peephole optimization that removes redundant `cvta.to.local` around frame-address computations and prefers direct `%SPL`-based local addressing.

Key symbols/configuration: `NVPTXPeephole`, `isCVTAToLocalCombinationCandidate`, `CombineCVTAToLocal`, opcodes `cvta_to_local[_64]`, `LEA_ADDRi[_64]`, frame registers `getFrameRegister` and `getFrameLocalRegister`.

Dependencies/integration: depends on `NVPTXRegisterInfo`, `NVPTXSubtarget`, and post-frame-index elimination form produced by `NVPTXPrologEpilogPass`. Added post-regalloc only under optimization.

Risks: assumes unique virtual-register defs and same-block producer/consumer layout. Erases original LEA only when it has one non-debug use; otherwise duplicate address computations remain.

Study notes: this is one of the few post-regalloc cleanups NVPTX can safely do despite its virtual-register-heavy pipeline.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXPrologEpilogPass.cpp`
Purpose: NVPTX-specific substitute for generic prolog/epilog insertion and frame-index elimination, adapted for a backend that keeps virtual registers unusually late.

Key symbols/configuration: `NVPTXPrologEpilogPass`, `replaceFrameIndexDebugInstr`, `calculateFrameObjectOffsets`, helper `AdjustStackOffset`, calls to `TFI.emitPrologue/emitEpilogue`.

Dependencies/integration: uses `MachineFrameInfo`, `TargetFrameLowering`, `TargetRegisterInfo`, DIExpression rewriting, and `TRI.eliminateFrameIndex`. Runs post-regalloc in place of disabled generic passes.

Risks: intentionally omits generic features noted in comments: no call stack handling, no scavenger, no stack protector path. Any divergence from generic frame-layout semantics must be maintained manually.

Study notes: understanding this file is important for NVPTX stack object placement and debug-location correctness after frame indices are resolved.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXProxyRegErasure.cpp`
Purpose: removes `ProxyReg*` pseudo-instructions inserted during SelectionDAG lowering to keep `callseq_end` alive, then rewrites uses of proxy outputs back to original registers.

Key symbols/configuration: `NVPTXProxyRegErasure`, `RemoveList`, `RAUWBatch`, handled opcodes `ProxyRegB1/B16/B32/B64`.

Dependencies/integration: machine-function pass run in `addPreRegAlloc()` after parameter forwarding and before later machine cleanups.

Risks: register replacement is use-only and does not revisit defs; correctness relies on `ProxyReg` semantics being pure forwarding. Replacement chaining is flattened one step by checking prior entries.

Study notes: this is a backend-internal cleanup for a SelectionDAG liveness hack, not a user-visible optimization.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXRegisterInfo.cpp`
Purpose: implements register naming, reserved-register policy, frame-index elimination, and DWARF/debug register mapping for NVPTX.

Key symbols/configuration: `getNVPTXRegClassName`, `getNVPTXRegClassStr`, `getReservedRegs`, `eliminateFrameIndex`, `getFrameRegister`, `getFrameLocalRegister`, `encodeRegisterForDwarf`, `addToDebugRegisterMap`, `getDwarfRegNum`.

Dependencies/integration: tied to generated register info (`NVPTXGenRegisterInfo.inc`), `NVPTXInstPrinter` register names, `MachineFrameInfo`, and `NVPTXTargetMachine` bitness.

Risks: frame-index elimination assumes the next operand is an immediate displacement. DWARF encoding uses CUDA-GDB’s register-name packing scheme and silently returns 0 for names longer than 8 bytes.

Study notes: notable backend quirk is treating `%Depot` as `%SP` for debug encoding because CUDA-GDB handles it better.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXRegisterInfo.h`
Purpose: declaration of the NVPTX register-info class and helper APIs for PTX register-class names/strings.

Key symbols/configuration: `NVPTXRegisterInfo`, `debugRegisterMap`, `getFrameLocalRegister`, `getStrPool`, `getName`, debug-map mutation/query methods.

Dependencies/integration: consumed by instruction info, frame lowering, debug emission, and asm printing.

Risks: mutable debug state behind const methods is deliberate; callers must clear/populate it correctly during asm emission.

Study notes: `getName(unsigned RegNo)` synthesizes stable internal names via `UniqueStringSaver`, useful for virtual-register-heavy emission.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXRegisterInfo.td`
Purpose: TableGen source for NVPTX registers and register classes.

Key symbols/configuration: special stack registers `VRFrame32/64`, `VRFrameLocal32/64`, `VRDepot`; small physical placeholder registers `P*`, `RS*`, `R*`, `RL*`, `RQ*`; `ENVREG0..31`; register classes `B1/B16/B32/B64/B128/SpecialRegs`.

Dependencies/integration: generates `NVPTXGenRegisterInfo.inc`, must stay consistent with `NVPTXUtilities::packed_types()` and runtime register-class naming helpers.

Risks: comments explicitly warn that adding vector types requires updating `packed_types()`. Register-class membership drives legalization and codegen assumptions.

Study notes: despite PTX’s virtual-register model, a minimal physical-register set is defined to satisfy LLVM’s SDAG/MachineInstr infrastructure.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXReplaceImageHandles.cpp`
Purpose: machine pass for older targets/interfaces that replaces texture/surface/image handle registers with concrete symbols or globals and rewrites opcodes from register-handle forms to indexed-symbol forms.

Key symbols/configuration: `NVPTXReplaceImageHandles`, `InstrsToRemove`, `processInstr`, `replaceImageHandle`, and the large opcode remapping helpers `suldRegisterToIndexOpcode`, `sustRegisterToIndexOpcode`, `texRegisterToIndexOpcode`, `samplerRegisterToIndexOpcode`, `queryRegisterToIndexOpcode`.

Dependencies/integration: depends on `NVPTXMachineFunctionInfo`, `NVPTXTargetMachine::getDrvInterface()`, `NVPTXSubtarget`, machine opcode flags (`NVPTXII::IsTexFlag`, `IsSuldMask`, `IsSustFlag`, `IsSurfTexQueryFlag`), and runs immediately after instruction selection.

Risks: heavily table-driven and brittle to opcode set changes; missing a mapping hits `llvm_unreachable`. Recursive replacement assumes handle defs are one of `LD_i64`, `texsurf_handles`, `nvvm_move_i64`, or `COPY`.

Study notes: the core semantic split is CUDA interface preserving argument param loads versus non-CUDA mode concretizing them to symbols.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXSelectionDAGInfo.cpp`
Purpose: provides NVPTX-specific SelectionDAG metadata, target-node names, memory-op classification, and custom verification exceptions.

Key symbols/configuration: `NVPTXSelectionDAGInfo`, `getTargetNodeName`, `isTargetMemoryOpcode`, `verifyTargetNode`, generated `NVPTXGenSDNodeInfo`.

Dependencies/integration: owned by `NVPTXSubtarget` and queried during SelectionDAG-based codegen.

Risks: manual switch lists must stay aligned with `NVPTXISD` enum additions. `verifyTargetNode` has a special exemption for `ProxyReg`, which indicates an intentional mismatch with generic verifier expectations.

Study notes: this is infrastructure glue for custom DAG nodes not fully represented in TableGen.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXSelectionDAGInfo.h`
Purpose: declares NVPTX custom DAG node opcodes and the SelectionDAG target-info subclass.

Key symbols/configuration: `NVPTXISD::NodeType` entries like `SETP_F16X2`, `ATOMIC_CMP_SWAP_B128`, `LoadV2/V4/V8`, `MLoad`, `LDUV2/V4`, `StoreV2/V4/V8`; class `NVPTXSelectionDAGInfo`.

Dependencies/integration: included by subtarget and lowering code; generated opcode boundary comes from `NVPTXGenSDNodeInfo.inc`.

Risks: memory-op range markers `FIRST_MEMORY_OPCODE`/`LAST_MEMORY_OPCODE` need maintenance as nodes are added.

Study notes: the comments around 128-bit atomics show how NVPTX models operations by splitting values into 64-bit halves.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXSetByValParamAlign.cpp`
Purpose: raises explicit alignment on byval parameters and propagates improved alignment to reachable loads at constant offsets, enabling better vectorized param accesses and better IR reasoning.

Key symbols/configuration: `setByValParamAlign`, `propagateAlignmentToLoads`, `setByValParamAlignment`, legacy/new-PM pass wrappers. Alignment policy delegates to `getFunctionParamOptimizedAlign`.

Dependencies/integration: depends on `NVPTXUtilities`, `DataLayout`, and load-use graph walking through `bitcast`, `addrspacecast`, and constant-offset `GEP`. Scheduled before `NVPTXLowerArgs`.

Risks: propagation only handles constant-offset reachability and only updates loads, not stores. Pass returns changed for every byval arg even if the attribute already matched, because load propagation still runs.

Study notes: this is mostly an IR metadata/attribute precision pass, but it is important because later alignment-aware transforms otherwise assume overly weak alignment.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXSubtarget.cpp`
Purpose: implements NVPTX subtarget initialization, PTX-version validation against SM targets, and feature-query helpers.

Key symbols/configuration: hidden opts `nvptx-no-f16-math`, `nvptx-no-f32x2`; helpers `SM/SMF/SMA`; `getMinPTXVersionForSM`; `initializeSubtargetDependencies`; feature predicates like `hasPTXWithFamilySMs`, `hasPTXWithAccelSMs`, `allowFP16Math`, `hasF32x2Instructions`, `hasNativeBF16Support`, `failIfClustersUnsupported`.

Dependencies/integration: builds on generated subtarget info, owns `NVPTXSelectionDAGInfo`, and is embedded in `NVPTXTargetMachine`.

Risks: the SM-to-min-PTX mapping is manually curated and must stay in sync with PTX ISA release history. Unknown SM versions call `llvm_unreachable`, so generated feature tables must remain consistent.

Study notes: `FullSmVersion` encodes base/family/accelerated variants and is central to new architecture-family feature gating.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXSubtarget.h`
Purpose: declares the NVPTX subtarget object and a large matrix of capability queries used across lowering, instruction selection, and validation.

Key symbols/configuration: stored state `TargetName`, `PTXVersion`, `FullSmVersion`, `SmVersion`, `InstrInfo`, `TLInfo`, `TSInfo`, `FrameLowering`; many boolean feature probes such as `hasAtomCas16`, `hasClusters`, `hasTcgen05InstSupport`, `hasFP8ConversionSupport`, `hasCvtaParam`, `hasPTXASUnreachableBug`.

Dependencies/integration: consumed broadly by TTI, target machine, lowering passes, and instruction selection; includes generated subtarget header.

Risks: feature predicates encode backend policy and PTX/SM compatibility knowledge directly in C++; maintenance burden is high as NVIDIA target families evolve.

Study notes: this header is the backend’s capability contract. Many higher-level decisions reduce to these helpers.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXTagInvariantLoads.cpp`
Purpose: tags global loads as invariant when they are provably from constant globals or read-only/noalias/grid-constant kernel pointer parameters.

Key symbols/configuration: `isInvariantLoad`, `markLoadsAsInvariant`, `tagInvariantLoads`, support for both `LoadInst` and `llvm.masked.load`.

Dependencies/integration: uses `getUnderlyingObjects`, kernel detection, `NVVMProperties` grid-constant checks, and writes `MD_invariant_load` metadata. It runs late in optimized IR pipeline.

Risks: analysis is intentionally shallow and local; only global AS loads are considered, and aliasing/write proofs are conservative. Already-tagged loads are skipped.

Study notes: this pass helps later load hoisting/caching decisions by exposing invariance that generic analysis may miss.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXTargetMachine.cpp`
Purpose: top-level NVPTX target-machine implementation, including target registration, pass registration, pass-pipeline construction, and NVPTX-specific IR/machine pass ordering.

Key symbols/configuration: hidden opts `disable-nvptx-load-store-vectorizer`, `disable-nvptx-ir-peephole`, `disable-nvptx-require-structured-cfg`, `nvptx-short-ptr`, `nvptx-early-byval-copy`; `LLVMInitializeNVPTXTarget`; `NVPTXTargetMachine` constructors; nested `NVPTXPassConfig`; helpers `addAddressSpaceInferencePasses`, `addStraightLineScalarOptimizationPasses`, `addIRPasses`, `addInstSelector`, `addPreRegAlloc`, `addPostRegAlloc`.

Dependencies/integration: central coordinator for nearly every file in this manifest. It wires legacy and new-PM registration, creates `NVPTXMachineFunctionInfo`, exposes TTI, and customizes disabled generic machine passes because NVPTX keeps virtual registers late.

Risks: pass ordering is correctness-sensitive, especially around `NVPTXLowerArgs`, address-space inference, unreachable workaround, and frame handling. Several hidden kill-switches indicate historical fragility or transition states.

Study notes: this file is the best roadmap for how the NVPTX backend pieces compose. The comments around disabled generic machine passes explain many downstream design choices.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXTargetMachine.h`
Purpose: declaration of `NVPTXTargetMachine` and 32/64-bit specializations.

Key symbols/configuration: fields `is64bit`, `drvInterface`, `Subtarget`, string pool; APIs `createPassConfig`, `createMachineFunctionInfo`, `registerEarlyDefaultAliasAnalyses`, `registerPassBuilderCallbacks`, `getTargetTransformInfo`, `getPredicatedAddrSpace`, and `isMachineVerifierClean()` returning false.

Dependencies/integration: used by pass config, TTI, subtarget access, asm/object-file emission setup.

Risks: `addPassesToEmitMC` hard-disables MCJIT-style machine-code emission. `isMachineVerifierClean() == false` documents backend divergence from standard machine-verifier expectations.

Study notes: the driver interface (`CUDA` vs `NVCL`) is a key axis for later behavior such as image-handle replacement and kernel pointer assumptions.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXTargetObjectFile.h`
Purpose: NVPTX object-file lowering declaration with simple section-selection overrides.

Key symbols/configuration: `NVPTXTargetObjectFile`, overrides `getSectionForConstant`, `getExplicitSectionGlobal`, and declaration of `SelectSectionForGlobal`.

Dependencies/integration: instantiated by `NVPTXTargetMachine`; returns `ReadOnlySection` for constants and `DataSection` for explicit globals in the visible code.

Risks: implementation of `SelectSectionForGlobal` is not shown here, so only the constant/explicit-global policy is visible.

Study notes: PTX is text-oriented, but LLVM still routes globals/constants through this object-file abstraction.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXTargetTransformInfo.cpp`
Purpose: NVPTX-specific `TargetTransformInfo` implementation for divergence analysis, intrinsic simplification, instruction-cost modeling, vectorization legality, address-space reasoning, and kernel launch-bound collection.

Key symbols/configuration: divergence helpers `readsThreadIndex`, `readsLaneId`, `isNVVMAtomic`, `isSourceOfDivergence`; intrinsic simplification via `convertNvvmIntrinsicToLlvm`, `handleSpaceCheckIntrinsics`; cost hooks `getInstructionCost`, `getArithmeticInstrCost`; vector/legality hooks; `getAssumedAddrSpace`, `collectKernelLaunchBounds`, `getValueUniformity`.

Dependencies/integration: depends on `NVPTXSubtarget`, `NVPTXTargetLowering`, `NVVMProperties`, LLVM instcombine hooks, and NVPTX address-space definitions. Returned from `NVPTXTargetMachine::getTargetTransformInfo()`.

Risks: large intrinsic simplification table must stay semantically aligned with FTZ/denormal behavior and NVVM intrinsic contracts. Divergence reasoning is conservative and intentionally over-approximates calls, atomics, and many loads.

Study notes: this file is where many generic optimizer decisions become NVPTX-aware. The intrinsic conversion logic is especially valuable for understanding how NVVM intrinsics are normalized back into generic LLVM IR.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXTargetTransformInfo.h`
Purpose: declaration of the NVPTX TTI implementation and its NVPTX-specific policy overrides.

Key symbols/configuration: `NVPTXTTIImpl`, stored `ST`/`TLI`, overrides for branch divergence, flat AS, vectorization legality, register counts/widths, reduction expansion, inline compatibility, inlining threshold multiplier, masked load/store legality, address-space rewrite hooks, launch-bound collection, partial-reduction invalidation, and uniformity.

Dependencies/integration: derives from `BasicTTIImplBase`; used through LLVM’s TTI facade.

Risks: some policies are intentionally approximate, e.g. `getNumberOfRegisters()` returning `1` to suppress heuristics while still enabling vectorizers.

Study notes: this header summarizes the backend’s optimization stance before the detailed logic in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXUtilities.cpp`
Purpose: miscellaneous shared NVPTX utility implementations, mostly around function argument alignment and PTX no-return emission policy.

Key symbols/configuration: hidden opt `nvptx-force-min-byval-param-align`; `getMaybeBitcastedCallee`; `getFunctionParamOptimizedAlign`; `getFunctionArgumentAlignment`; `getFunctionByValParamAlign`; `shouldEmitPTXNoReturn`.

Dependencies/integration: used by alignment-setting/lowering code and potentially by lowering/emission that needs PTX ABI decisions.

Risks: alignment policy combines ABI, linkage, address-taken status, and optional forced minimums; callers must understand these are backend policy helpers, not pure ABI queries. `shouldEmitPTXNoReturn` only handles `Function` or `CallInst`.

Study notes: the byval alignment helpers explain why some internal device functions can legally get stronger-than-ABI parameter alignment.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXUtilities.h`
Purpose: declarations and inline utilities shared across the NVPTX backend.

Key symbols/configuration: alignment helper declarations; inline ABI helpers `promoteScalarArgumentSize`, `shouldPassAsArray`; namespace `NVPTX` helpers `packed_types`, `isPackedVectorTy`, `isPackedElementTy`, `getValidPTXIdentifier`, enum-to-string printers for `Ordering`, `Scope`, and `AddressSpace`.

Dependencies/integration: included broadly by lowering, target info, and utility code; relies on `NVPTX.h` enums and LLVM IR/type utilities.

Risks: comments explicitly require `packed_types()` to remain synchronized with register classes in `NVPTXRegisterInfo.td`. Identifier sanitization replaces any invalid character with the literal sequence `"_$_"`.

Study notes: this header is the small shared vocabulary layer for PTX ABI/layout/naming assumptions used throughout the backend.
