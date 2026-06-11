## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVVectorMaskDAGMutation.cpp`
- Purpose: machine-scheduler DAG mutation that adds artificial edges between RVV mask producers and `v0` users to shorten overlapping live ranges for mask values.
- Key symbols: `isCopyToV0`, `isSoleUseCopyToV0`, `RISCVVectorMaskDAGMutation::apply`, `createRISCVVectorMaskDAGMutation`; it tracks pending mask defs in `DefMask` and the latest `v0` user in `NearestUseV0SU`.
- Dependencies/integration: uses `ScheduleDAGInstrs`, `SUnit`, `SDep`, `MachineInstr`, `TargetRegisterInfo`, and RISC-V TSFlags/LMUL helpers; this is a backend-specific workaround for pressure tracking limits around physical `V0`.
- Risks/study notes: logic depends on COPY patterns into physical `V0` and only approximates pressure; LMUL=8 is explicitly exempted in one path, with a FIXME noting a better `RegPressureTracker`-based solution.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVVectorPeephole.cpp`
- Purpose: post-isel `MachineFunctionPass` that canonicalizes and folds RVV pseudos, especially masks, `vmv/vmerge`, AVL-to-VLMAX, and whole-register load/store forms.
- Key symbols: `convertToVLMAX`, `convertToWholeRegister`, `convertToUnmasked`, `convertAllOnesVMergeToVMv`, `convertSameMaskVMergeToVMv`, `foldUndefPassthruVMV_V_V`, `foldVMV_V_V`, `foldVMergeToMask`, plus helpers like `hasSameEEW`, `isAllOnesMask`, `ensureDominates`, `lookThruCopies`.
- Dependencies/integration: relies on `RISCV::getMaskedPseudoInfo`, `RISCVII` operand numbering/policy helpers, `MachineRegisterInfo`, `TargetInstrInfo`, `RISCVSubtarget`, and SSA machine properties; it runs over each MBB twice, first folding `vmerge` into masked producers, then applying other simplifications.
- Risks/study notes: many transforms are correctness-sensitive around VL ordering, EEW/SEW matching, passthru semantics, tail/mask policy bits, and dominance/movability; several paths mutate operands and reg classes in place, so this file is central for understanding RVV pseudo normalization before later lowering.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVZacasABIFix.cpp`
- Purpose: IR `FunctionPass` that inserts a leading `fence seq_cst` before `atomic cmpxchg` when Zacas is enabled and the failure ordering is `SequentiallyConsistent`.
- Key symbols: `RISCVZacasABIFix`, `visitAtomicCmpXchgInst`, `runOnFunction`; implemented with `InstVisitor` and `IRBuilder`.
- Dependencies/integration: requires `TargetPassConfig` to fetch `RISCVTargetMachine`/`RISCVSubtarget`; preserves CFG and runs only when `hasStdExtZacas()` is true.
- Risks/study notes: deliberately narrow ABI fix; only failure ordering is checked, not success ordering, because the comment says this covers a hook gap in `AtomicExpandPass`. Good file to study for backend IR-level ABI patches.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVZilsdOptimizer.cpp`
- Purpose: pre-register-allocation RV32+Zilsd optimization pass that reschedules `LW`/`SW` pairs and replaces them with `PseudoLD_RV32_OPT` / `PseudoSD_RV32_OPT`, setting register-pair hints for later allocation.
- Key symbols: `RISCVPreAllocZilsdOpt`, `MemoryOffsetKind`, `getMemoryOpOffset`, `canFormLdSdPair`, `isSafeToMove`, `rescheduleOps`, `rescheduleLoadStoreInstrs`; flags/statistics include `DisableZilsdOpt`, `MaxRescheduleDistance`, `NumLDFormed`, `NumSDFormed`.
- Dependencies/integration: uses `AAResultsWrapperPass`, `MachineDominatorTreeWrapperPass`, `MachineRegisterInfo`, `MachineInstrBuilder`, `RISCVRegisterInfo` hint enums, and subtarget alignment policy via `getZilsdAlign()`.
- Risks/study notes: only handles simple `LW`/`SW` with one MMO and conservative alias/motion checks; correctness hinges on offset-kind matching, alignment, duplicate base+offset window splitting, and pre-RA register pairing. The comment says post-RA cleanup lives elsewhere.

## `sources/llvm-project/llvm/lib/Target/RISCV/TargetInfo/CMakeLists.txt`
- Purpose: builds the `LLVMRISCVInfo` component library from `RISCVTargetInfo.cpp`.
- Key configuration: links `MC` and `Support`; adds the library to the `RISCV` component.
- Dependencies/integration: this is the target-info layer, separate from codegen and MC desc.
- Risks/study notes: minimal build glue; useful for locating where RISC-V target registration begins in the build graph.

## `sources/llvm-project/llvm/lib/Target/RISCV/TargetInfo/RISCVTargetInfo.cpp`
- Purpose: defines singleton `Target` objects for `riscv32`, `riscv64`, and big-endian variants, and registers them with LLVM.
- Key symbols: `getTheRISCV32Target`, `getTheRISCV64Target`, `getTheRISCV32beTarget`, `getTheRISCV64beTarget`, `LLVMInitializeRISCVTargetInfo`.
- Dependencies/integration: uses `TargetRegistry::RegisterTarget` and `Triple` enums; this is the entry point that makes the targets visible to the rest of LLVM.
- Risks/study notes: registration strings and triple mappings are ABI/user-facing; big-endian targets are registered without JIT flag customization beyond defaults shown here.

## `sources/llvm-project/llvm/lib/Target/RISCV/TargetInfo/RISCVTargetInfo.h`
- Purpose: declares the exported `Target` accessors for the four RISC-V target variants.
- Key symbols: the four `getTheRISCV*Target()` declarations.
- Dependencies/integration: consumed by registration and other target-description code.
- Risks/study notes: simple interface header; useful anchor when tracing target initialization.

## `sources/llvm-project/llvm/lib/Target/RegisterTargetPassConfigCallback.cpp`
- Purpose: global registry for `RegisterTargetPassConfigCallback` instances that can mutate `TargetPassConfig` during target-machine initialization.
- Key symbols: static `TargetPassConfigCallbacks`, `invokeGlobalTargetPassConfigCallbacks`, constructor/destructor of `RegisterTargetPassConfigCallback`.
- Dependencies/integration: depends on `RegisterTargetPassConfigCallback.h`; callbacks are stored process-globally and invoked with `TargetMachine`, `PassManagerBase`, and `TargetPassConfig`.
- Risks/study notes: lifetime/order is global-state driven; destructor erases from the vector, so static destruction order or concurrent registration could matter, though no synchronization is visible here.

## `sources/llvm-project/llvm/lib/Target/SPIRV/Analysis/CMakeLists.txt`
- Purpose: builds `LLVMSPIRVAnalysis` from `SPIRVConvergenceRegionAnalysis.cpp`.
- Key configuration: links `Analysis`, `Core`, `Support`, `TransformUtils`; adds to `SPIRV` component.
- Dependencies/integration: isolates analysis functionality from the main SPIR-V codegen library.
- Risks/study notes: build-only, but it highlights that convergence-region analysis is a separately linkable subcomponent.

## `sources/llvm-project/llvm/lib/Target/SPIRV/Analysis/SPIRVConvergenceRegionAnalysis.cpp`
- Purpose: computes a tree of SPIR-V convergence regions over LLVM IR CFGs, mainly loop-based, with optional convergence tokens.
- Key symbols: `getConvergenceTokenInternal`, `findParentRegion`, `ConvergenceRegionAnalyzer`, `findPathsToMatch`, `findExitNodes`, `getConvergenceRegions`, legacy/new PM pass entry points.
- Dependencies/integration: uses `LoopInfo`, `DominatorTree`, convergence intrinsics / operand bundles, and assumes simplified loops (`LoopSimplify`); regions are rooted at the function entry and nested by block containment.
- Risks/study notes: analysis is loop-centric and recursively walks successors without an explicit visited set, relying on simplified loops and back-edge filtering; region growth for loops with tokens extends through reachable matching-token paths from exiting blocks, so token placement semantics matter.

## `sources/llvm-project/llvm/lib/Target/SPIRV/Analysis/SPIRVConvergenceRegionAnalysis.h`
- Purpose: declares the convergence-token helpers, `ConvergenceRegion`/`ConvergenceRegionInfo` data structures, and both legacy/new PM analysis wrappers.
- Key symbols: `ConvergenceRegion` fields (`Parent`, `Children`, `ConvergenceToken`, `Entry`, `Exits`, `Blocks`), move-only ownership model, `SPIRVConvergenceRegionAnalysisWrapperPass`, `SPIRVConvergenceRegionAnalysis`.
- Dependencies/integration: ties IR analysis to pass manager APIs and exposes mutable or const access to the top-level region.
- Risks/study notes: memory ownership is manual (`new`/`delete`, `releaseMemory`), so move semantics are carefully constrained; `DT`/`LI` references live inside each region but are not directly used in this header.

## `sources/llvm-project/llvm/lib/Target/SPIRV/CMakeLists.txt`
- Purpose: top-level build script for the SPIR-V backend, its TableGen products, component grouping, and subdirectories.
- Key configuration: emits asm writer, GlobalISel, instr/reg/subtarget/tables, and pre-legalizer combiner includes; builds `SPIRVCodeGen` from a large source set and links core LLVM codegen libraries plus `SPIRVAnalysis`, `SPIRVDesc`, `SPIRVInfo`.
- Dependencies/integration: establishes the full backend composition and adds `MCTargetDesc`, `TargetInfo`, and `Analysis` subdirs.
- Risks/study notes: this file is the best high-level map of backend subsystems and generated artifacts.

## `sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/CMakeLists.txt`
- Purpose: builds `LLVMSPIRVDesc`, the SPIR-V MC/description layer.
- Key configuration: sources include base info, asm info, target desc, streamer, asm backend, code emitter, and inst printer; links `CodeGenTypes`, `MC`, `SPIRVInfo`, `Support`, `TargetParser`.
- Dependencies/integration: sits between target-info and full codegen, providing assembler/object emission support.
- Risks/study notes: useful for separating MC concerns from higher-level SPIR-V lowering.

## `sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVAsmBackend.cpp`
- Purpose: minimal MC asm backend that creates an `MCSPIRVObjectTargetWriter`.
- Key symbols: `SPIRVAsmBackend`, `applyFixup` no-op, `createObjectTargetWriter`, `writeNopData` returning `false`, `createSPIRVAsmBackend`.
- Dependencies/integration: depends on LLVM MC object-writing APIs and always uses little-endian backend construction.
- Risks/study notes: fixups are intentionally ignored here, implying SPIR-V emission path avoids normal relocation-style patching in this layer.

## `sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVBaseInfo.cpp`
- Purpose: implements mnemonic/version/capability/environment/extension lookup helpers for SPIR-V symbolic operands and extended instruction metadata.
- Key symbols: lookup wrapper functions like `getSymbolicOperandMnemonic`, `getSymbolicOperandMinVersion`, `getSymbolicOperandCapabilities`, `getExtInstSetName`, `getExtInstName`, `getSpirvBuiltInIdByName`; generated tables come from `SPIRVGenTables.inc`.
- Dependencies/integration: central utility layer consumed by printer/emitter/analysis code; handles both single enumerants and bitmask-style symbolic operands.
- Risks/study notes: many functions assume table ordering/grouping, scanning forward until category/value changes; `getExtInstSetFromString` is partial and `llvm_unreachable` on unknown names.

## `sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVBaseInfo.h`
- Purpose: declares SPIR-V generated enums, helper query APIs, container aliases, and `getSPIRVStringOperand`.
- Key symbols: namespace enum declarations from `SPIRVGenTables.inc`, `ExtendedBuiltin`, `InstFlags`, helper APIs for mnemonic/version/capability/extension lookup, template `getSPIRVStringOperand`.
- Dependencies/integration: shared foundational header for MC and backend code needing symbolic SPIR-V metadata.
- Risks/study notes: `getSPIRVStringOperand` assumes SPIR-V string encoding in 32-bit immediate words and stops on first non-immediate or null terminator.

## `sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVInstPrinter.cpp`
- Purpose: prints `MCInst` objects as SPIR-V text assembly, with extensive custom handling for SPIR-V variadic encodings and symbolic operands.
- Key symbols: `printInst`, `printOperand`, `printStringImm`, `printOpDecorate`, `printOpExtInst`, `printUnknownType`, `printOpConstantVarOps`, `recordIntType`, `recordOpExtInstImport`; state maps `ExtInstSetIDs` and `IntTypeBitwidths`.
- Dependencies/integration: uses generated asm writer, `SPIRVBaseInfo` symbolic lookup helpers, `MCInstrDesc`, and SPIR-V-specific opcode knowledge to print textual forms accepted by tools such as `spirv-as`.
- Risks/study notes: correctness depends on operand ordering/flags established earlier, especially for unknown/custom variadic operands, 64-bit `OpSwitch` literals, string packing, and arbitrary-precision integer constants.

## `sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVInstPrinter.h`
- Purpose: declares the SPIR-V MC instruction printer and its SPIR-V-specific helpers/state.
- Key symbols: `SPIRVInstPrinter` methods for operands, strings, decorations, extensions, variadic printing, and generated writer hooks.
- Dependencies/integration: derives from `MCInstPrinter`; caches extension-set IDs and integer bitwidth metadata between printed instructions.
- Risks/study notes: stateful printer means earlier instructions (`OpTypeInt`, `OpExtInstImport`) affect later formatting.

## `sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVMCAsmInfo.cpp`
- Purpose: defines SPIR-V assembly syntax properties.
- Key configuration: little-endian, no `.file` single-parameter form, no `.type/.size`, `MinInstAlignment = 4`, `CodePointerSize = 4`, comment string `;`, no function alignment, no visibility attrs, and always omits section directives.
- Dependencies/integration: implements `SPIRVMCAsmInfo`.
- Risks/study notes: reflects SPIR-V text format rather than ELF-like assembly; section suppression is unconditional.

## `sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVMCAsmInfo.h`
- Purpose: declares `SPIRVMCAsmInfo`.
- Key symbols: constructor and `shouldOmitSectionDirective` override.
- Dependencies/integration: used during target MC registration.
- Risks/study notes: straightforward declaration layer.

## `sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVMCCodeEmitter.cpp`
- Purpose: encodes SPIR-V `MCInst` into binary word streams.
- Key symbols: `SPIRVMCCodeEmitter`, `encodeInstruction`, `encodeUnknownType`, helpers `hasType`, `emitOperand`, `emitTypedInstrOperands`, `emitUntypedInstrOperands`, generated `getBinaryCodeForInstr`.
- Dependencies/integration: relies on generated opcode encodings and `SPIRV::getIDFromRegister`; encodes the SPIR-V first word as `<word-count><opcode>`.
- Risks/study notes: special-cases result-type/result-id ordering because MCInst operand order differs from binary SPIR-V operand order for typed defs; unknown opcodes use custom `UNKNOWN_type` layout.

## `sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVMCTargetDesc.cpp`
- Purpose: registers SPIR-V MC layer components for all SPIR-V targets.
- Key symbols: creators for `MCInstrInfo`, `MCRegisterInfo`, `MCSubtargetInfo`, `MCInstPrinter`, `MCInstrAnalysis`, and `LLVMInitializeSPIRVTargetMC`.
- Dependencies/integration: wires together generated MC info, `SPIRVInstPrinter`, `SPIRVMCAsmInfo`, code emitter, asm backend, and target streamer for `spirv32`, `spirv64`, and logical SPIR-V targets.
- Risks/study notes: `createSPIRVMCRegisterInfo` does not initialize concrete register metadata here, reflecting SPIR-V’s virtual-ID style model.

## `sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVMCTargetDesc.h`
- Purpose: declares MC factory entry points and includes generated SPIR-V register/instruction/subtarget enums.
- Key symbols: `createSPIRVMCCodeEmitter`, `createSPIRVAsmBackend`, generated `GET_*` includes, `SPIRV::getIDFromRegister`.
- Dependencies/integration: foundational header shared by MC/backend code.
- Risks/study notes: `getIDFromRegister` assumes SPIR-V IDs are encoded by setting bit 31 in LLVM register numbers.

## `sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVTargetStreamer.cpp`
- Purpose: trivial constructor/destructor implementation for `SPIRVTargetStreamer`.
- Key symbols: `SPIRVTargetStreamer::SPIRVTargetStreamer`, destructor.
- Dependencies/integration: complements target streamer registration.
- Risks/study notes: no behavior beyond base wiring.

## `sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVTargetStreamer.h`
- Purpose: declares the SPIR-V target streamer.
- Key symbols: `changeSection` override implemented as a no-op.
- Dependencies/integration: derived from `MCTargetStreamer`; used by assembler output registration.
- Risks/study notes: no section-switch behavior, consistent with SPIR-V’s flat logical layout.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRV.h`
- Purpose: central header declaring SPIR-V backend pass factories and pass-initialization functions.
- Key symbols: creation APIs for preparation, legalization, structurization, GlobalISel phases, asm printer, module/global lowering, and convergence analysis initialization.
- Dependencies/integration: ties the SPIR-V target machine/subtarget to both legacy and newer pass infrastructure.
- Risks/study notes: broad interface surface; useful index for backend pipeline stages.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRV.td`
- Purpose: top-level TableGen definition for the SPIR-V target.
- Key configuration: includes register, bank, instruction, combiner, and builtin `.td` files; remaps pseudo pointer operands with `pID`; defines `SPIRVInstrInfo`, a generic processor, `SPIRVInstPrinter`, and the `SPIRV` target using that instruction set and writer.
- Dependencies/integration: drives generated MC/codegen artifacts referenced throughout the backend.
- Risks/study notes: high-value starting point for understanding generated enums/tables and instruction printer generation.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVAPI.cpp`
- Purpose: exported C API for translating an LLVM `Module` to binary SPIR-V in-memory.
- Key symbols: `InitializeSPIRVTarget`, `SPIRVTranslate`, `SPIRVTranslateModule`; handles extension-name parsing, target lookup, target machine creation, subtarget extension enablement, data layout setup, pass manager construction, and file emission to a string.
- Dependencies/integration: depends on target registration (`LLVMInitializeSPIRV*`), `SPIRVExtensionsParser`, `SPIRVTargetMachine`/`SPIRVSubtarget`, legacy pass manager, `TargetLibraryInfo`, and `addPassesToEmitFile`.
- Risks/study notes: API is legacy-pass-manager based and mutates module target triple/data layout; errors are surfaced through `ErrMsg`, and the older `SPIRVTranslateModule` wrapper parses string options only loosely.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVAPI.h`
- Purpose: declares the exported `SPIRVTranslateModule` C API.
- Key symbols: `extern "C" bool SPIRVTranslateModule(...)`.
- Dependencies/integration: public-facing API shim around the implementation in `SPIRVAPI.cpp`.
- Risks/study notes: header only exposes the compatibility wrapper, not the fuller `SPIRVTranslate` overload shown in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVAsmPrinter.cpp`
- Purpose: custom `AsmPrinter` that emits SPIR-V logical module sections and function bodies as SPIR-V assembly/object-stream instructions.
- Key symbols: `SPIRVAsmPrinter`, `outputModuleSections`, `outputGlobalRequirements`, `outputEntryPoints`, `outputExecutionMode`, `outputAnnotations`, `outputFPFastMathDefaultInfo`, `emitInstruction`, `emitOpLabel`, `emitEndOfAsmFile`, `doInitialization`; state includes `ModuleSectionsEmitted`, `MAI`, `NSDebugHandler`, label tracking.
- Dependencies/integration: tightly coupled to `SPIRVModuleAnalysis`, `SPIRVMCInstLower`, `SPIRVNonSemanticDebugHandler`, target/subtarget info, MC object writer, and module metadata/attributes; it enforces SPIR-V module layout ordering explicitly rather than relying on generic asm-printer flow.
- Risks/study notes: this is a core backend file with many policy decisions: service-function hiding, final bound computation, execution mode synthesis from metadata/attrs, debug info staging, interface construction, and FP fast-math default encoding. Changes here directly affect emitted module validity and layout.
