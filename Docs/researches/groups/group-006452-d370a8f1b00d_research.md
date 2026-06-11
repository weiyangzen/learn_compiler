## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCExpr.h`
- Purpose: declares AMDGPU-specific `MCTargetExpr` subclass used to carry target-only MC expressions through asm parsing, folding, printing, and relocation emission.
- Important symbols: `AMDGPUMCExpr::VariantKind` covers metadata/resource computations (`AGVK_Or`, `AGVK_Max`, `AGVK_ExtraSGPRs`, `AGVK_TotalNumVGPRs`, `AGVK_AlignTo`, `AGVK_Occupancy`, `AGVK_InstPrefSize`, literal wrappers); `Specifier` models symbol relocation suffixes like `@gotpcrel`, `@rel64`, `@abs64`.
- Dependencies: LLVM MC layer types (`MCExpr`, `MCAssembler`, `MCValue`, `MCStreamer`, `MCFragment`, `MCContext`); helper namespace functions expose folding/printing/literal inspection to the rest of the AMDGPU backend.
- Integration role: this is the type boundary between generic MC expressions and AMDGPU metadata/resource expressions used later by kernel descriptor and streamer code.
- Risks/study notes: many behaviors are only declared here; the file signals that some expressions may not fully evaluate until assembler context is available, and that “target expr” classification is broad (`classof` accepts any `MCExpr::Target`), so callers must know they truly have an AMDGPU expression.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCKernelDescriptor.cpp`
- Purpose: builds default HSA kernel descriptor MC expressions and provides bitfield set/get helpers over `MCExpr` trees rather than concrete integers.
- Important symbols: `MCKernelDescriptor::getDefaultAmdhsaKernelDescriptor`, `bits_set`, `bits_get`. Defaults are assembled from `MCConstantExpr`, `MCBinaryExpr`, and `MCUnaryExpr`.
- Dependencies: ISA version parsing (`getIsaVersion`), subtarget feature bits (`FeatureDX10ClampAndIEEEMode`, `FeatureWavefrontSize32`, `FeatureCuMode`, `FeatureTgSplit`), and `amdhsa::*` bitfield constants from `AMDHSAKernelDescriptor.h`.
- Integration role: supplies the base descriptor state later printed as `.amdhsa_*` directives or emitted into ELF kernel descriptor objects.
- Risks/study notes: all fields remain symbolic `MCExpr`s, so downstream folding quality matters; feature-gated defaults are architecture-sensitive, especially gfx10+ WGP/wave32 bits and gfx90a TG split.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCKernelDescriptor.h`
- Purpose: declares the MC-layer representation of an AMDHSA kernel descriptor as a bundle of `const MCExpr *` fields.
- Important symbols: `MCKernelDescriptor` fields match key descriptor words (`group_segment_fixed_size`, `private_segment_fixed_size`, `compute_pgm_rsrc{1,2,3}`, `kernel_code_properties`, `kernarg_preload`); static helpers `getDefaultAmdhsaKernelDescriptor`, `bits_set`, `bits_get`.
- Dependencies: `llvm/Support/AMDHSAKernelDescriptor.h` for layout/bitfield constants; forward declarations keep this header light.
- Integration role: shared data contract between assembler/parser/resource accounting code and target streamers that render or serialize descriptors.
- Risks/study notes: no ownership or validation exists here; null/default field handling is left to callers and emitters.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCTargetDesc.cpp`
- Purpose: registers AMDGPU/R600 MC target components and implements small MC analysis helpers.
- Important symbols: creators for `MCInstrInfo`, `MCRegisterInfo`, `MCSubtargetInfo`, `MCInstPrinter`, target streamers, and streamer/object backends; `AMDGPUMCInstrAnalysis::evaluateBranch` and `updateState`.
- Dependencies: generated instruction/register/subtarget tables, `TargetRegistry`, AMDGPU/R600 printers and streamers, feature bits such as `FeatureWavefrontSize32/64`, `FeatureAssemblerPermissiveWavesize`, and gfx12 VGPR-MSB instructions.
- Integration role: this is the MC registration entrypoint (`LLVMInitializeAMDGPUTargetMC`) that wires AMDGPU into LLVM’s asm/disasm/object pipeline.
- Risks/study notes: wave-size normalization is intentionally corrective and may toggle requested features; `evaluateBranch` assumes operand 0 is a 16-bit PC-relative immediate scaled by 4.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCTargetDesc.h`
- Purpose: public MC-target declaration surface for AMDGPU-specific code emitter/backend/object-writer factories and MC instruction analysis.
- Important symbols: `AMDGPUDwarfFlavour`, `createGCNMCRegisterInfo`, `createAMDGPUMCCodeEmitter`, `createAMDGPUAsmBackend`, `createAMDGPUELFObjectWriter`, and `AMDGPU::AMDGPUMCInstrAnalysis`.
- Dependencies: LLVM MC interfaces plus generated enum headers (`AMDGPUGenRegisterInfo.inc`, `AMDGPUGenInstrInfo.inc`, `AMDGPUGenSubtargetInfo.inc`).
- Integration role: included by other AMDGPU MC components and external users needing target-specific MC construction APIs.
- Risks/study notes: `AMDGPUMCInstrAnalysis` carries mutable per-stream state (`VgprMSBs`), so consumers must call `resetState()` between independent decode streams.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUTargetStreamer.cpp`
- Purpose: implements asm and ELF target streamers for AMDGPU, including metadata emission, ELF flags, kernel descriptor rendering, LDS symbol handling, code-end padding, and `.amdgpu.info` serialization.
- Important symbols: `ForceGenericVersion` test knob; `getArchNameFromElfMach`/`getElfMach`; `AMDGPUTargetAsmStreamer` and `AMDGPUTargetELFStreamer` overrides; shared `forEachInfoScope` helper that canonicalizes per-function info emission.
- Dependencies: AMDGPU metadata verifier, target parser, ELF constants, PAL metadata support, `AMDGPUMCExpr` folding/printing, `MCKernelDescriptor`, `InfoSectionData`, and `MCELFStreamer`.
- Integration role: converts MC-layer AMDGPU state into human-readable directives or ELF sections/notes/header flags. It is the main ABI-facing serialization logic in this subset.
- Risks/study notes: large architecture/version switch tables are easy to drift; `EmitAmdhsaKernelDescriptor` is highly feature- and code-object-version-sensitive; ELF emission contains a FIXME around `R_AMDGPU_REL64` vs `ABS64`; string table offsets for `.amdgpu.info` use `UINT32_MAX` as “empty” sentinel.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUTargetStreamer.h`
- Purpose: declares the AMDGPU target streamer abstraction and the data structures it emits.
- Important symbols: `AMDGPU::FuncInfo`, `AMDGPU::InfoSectionData`, base `AMDGPUTargetStreamer`, and final `AMDGPUTargetAsmStreamer` / `AMDGPUTargetELFStreamer`.
- Dependencies: `AMDGPUBaseInfo`, PAL metadata, `MCStreamer`, `MCSymbol`, `msgpack::Document`, `MCSubtargetInfo`, `MCKernelDescriptor`.
- Integration role: common interface between parser/asm printer code and the two concrete backends for textual asm and ELF object output.
- Risks/study notes: base class defaults are mostly no-ops; callers must ensure `initializeTargetID` is run exactly once before features or ELF flags relying on it are queried.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/CMakeLists.txt`
- Purpose: builds the `LLVMAMDGPUDesc` component library for AMDGPU MC target-description code.
- Important configuration: compiles MC/backend/printer/streamer sources for both AMDGPU and R600; links against `AMDGPUInfo`, `AMDGPUUtils`, `BinaryFormat`, `CodeGenTypes`, `Core`, `MC`, `Support`, `TargetParser`; adds the library to the `AMDGPU` component.
- Dependencies: build graph makes this library the aggregation point for the MC description subset shown here.
- Integration role: CMake registration ensures these sources participate in the AMDGPU backend build and expose their symbols to the rest of LLVM.
- Risks/study notes: source list order is conventional, not semantic, but missing a file here would silently drop target functionality from the component.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/R600InstPrinter.cpp`
- Purpose: prints R600-family MC instructions as assembly syntax.
- Important symbols: `printInst`, `printOperand`, and operand-format helpers like `printBankSwizzle`, `printLiteral`, `printRSel`, `printOMOD`, `printUpdateExecMask`, `printWrite`.
- Dependencies: base `MCInstPrinter`, shared `AMDGPUInstPrinter::printIfSet`, `R600GenAsmWriter.inc`, `MCExpr` printing through `MAI`.
- Integration role: textual disassembly/assembly output path for the legacy R600 backend.
- Risks/study notes: several helpers silently print nothing for unrecognized encodings; `printLiteral` shows both integer bits and float reinterpretation for immediates, which is useful but unusual; missing operands print placeholder comments instead of hard failure.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/R600InstPrinter.h`
- Purpose: declares the R600 instruction printer interface and all custom operand-formatting hooks used by generated asm-writer code.
- Important symbols: constructor, `printInst`, `getMnemonic`, `printInstruction`, `getRegisterName`, and the per-operand helpers mirrored in the `.cpp`.
- Dependencies: only `llvm/MC/MCInstPrinter.h`.
- Integration role: bridge header between generated R600 asm-writer code and LLVM’s MC printer framework.
- Risks/study notes: formatting behavior is split between generated code and these helpers, so understanding a printed instruction often requires both.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/R600MCCodeEmitter.cpp`
- Purpose: encodes R600/R700/Evergreen/Cayman MC instructions into little-endian binary words.
- Important symbols: `R600MCCodeEmitter::encodeInstruction`, `getMachineOpValue`, `getHWReg`, `emit`, and generated `getBinaryCodeForInstr`.
- Dependencies: `R600Defines.h` macros (`IS_VTX`, `IS_TEX`, `HAS_NATIVE_OPERANDS`, `HW_REG_MASK`), `MCFixup::create(..., FK_SecRel_4)` for expression operands, and generated emitter tables.
- Integration role: core object-code emission path for the R600 backend, including special multiword packing for VTX and TEX instructions.
- Risks/study notes: some pseudo/control opcodes are silently skipped (`RETURN`, `FETCH_CLAUSE`, `ALU_CLAUSE`, `BUNDLE`, `KILL`); literal-expression fixups assume section-relative rodata placement at code end; OP1/OP2 opcode bit reshuffling is architecture-specific and easy to overlook.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/R600MCTargetDesc.cpp`
- Purpose: provides R600-specific `MCInstrInfo` construction.
- Important symbols: `createR600MCInstrInfo`, `InitR600MCInstrInfo`, generated `R600GenInstrInfo.inc`.
- Dependencies: generated instruction description tables and `SubtargetFeature` support.
- Integration role: small R600-only piece used by the broader AMDGPU MC registration code.
- Risks/study notes: minimal file; all meaningful instruction metadata lives in generated tables, not here.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/R600MCTargetDesc.h`
- Purpose: declares R600 MC factory functions and exposes generated register/instruction/subtarget enums.
- Important symbols: `createR600MCCodeEmitter`, `createR600MCInstrInfo`, generated enum includes for register, instruction, scheduling, and subtarget info.
- Dependencies: generated `R600Gen*.inc` files.
- Integration role: public R600 MC target-description header consumed by printer, emitter, and pass code.
- Risks/study notes: as with the AMDGPU MC header, most semantics come from generated tables, so this header is an index more than an implementation.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MIMGInstructions.td`
- Purpose: TableGen source defining the AMDGPU MIMG/VIMAGE/VSAMPLE image-memory instruction families, their cross-generation encodings, operand layouts, opcode metadata tables, and optimization mapping tables.
- Important symbols/configuration: `MIMGEncoding` enum family; `MIMGBaseOpcode` properties (`Store`, `Atomic`, `Sampler`, `Gather4`, `Gradients`, `HasD16`, `MSAA`, `BVH`, `NoReturn`, `PointSampleAccel`); `MIMGInfoTable`, `MIMGDimInfoTable`, `ImageDimIntrinsicTable`; multiclasses for load/store/atomic/sample/gather/BVH/tensor instruction generation across gfx6-gfx13.
- Dependencies: extensive TableGen infrastructure (`GenericEnum`, `GenericTable`, `SearchIndex`, target predicates, register operands, sample/intrinsic descriptors defined elsewhere in included AMDGPU `.td` files).
- Integration role: this is the schema that drives generated assembler/disassembler/codegen metadata for image instructions, including renamed mnemonics, NSA variants, no-return atomics, intrinsic lookup tables, and peephole optimization mappings (`LZ`, `MIP`, `Bias`, `Offset`, `G16`).
- Risks/study notes: this file is dense and declarative; many “same opcode, different encoding/operand packing” cases are encoded through multiclasses, so bugs often come from predicate or addr-size generation rather than a single instruction definition. Partial-NSA handling on gfx11+ and renamed gfx12+ atomic mnemonics are especially worth tracing carefully.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600.h`
- Purpose: declares R600-specific codegen passes and pass-initialization entrypoints.
- Important symbols: factory functions like `createR600VectorRegMerger`, `createR600ExpandSpecialInstrsPass`, `createR600EmitClauseMarkers`, `createR600ClauseMergePass`, `createR600Packetizer`, `createR600ControlFlowFinalizer`, `createR600ISelDag`, `createR600OpenCLImageTypeLoweringPass`; pass IDs and `initialize*Pass` declarations.
- Dependencies: LLVM pass infrastructure (`FunctionPass`, `ModulePass`, `PassRegistry`, `TargetMachine`, `CodeGenOptLevel`).
- Integration role: common declaration hub tying the legacy R600 pass pipeline together.
- Risks/study notes: this header exposes pass ordering-sensitive pieces; the comments in implementation files matter because correctness depends on running them in the intended sequence.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600.td`
- Purpose: top-level TableGen target description for the R600 backend.
- Important symbols/configuration: defines subregister indices `sub0`-`sub15`, includes register/schedule/processor/instruction description files, enables `RemapAllTargetPseudoPointerOperands<R600_Addr>`, declares `R600InstrInfo`, `R600` target, and `CC_R600` calling convention mapping `v4f32`/`v4i32` arguments to `T0_XYZW`-`T32_XYZW`.
- Dependencies: `llvm/Target/Target.td` and multiple AMDGPU/R600-specific included `.td` files.
- Integration role: root declarative entrypoint for generating R600 registers, instructions, subtargets, and ABI calling-convention support.
- Risks/study notes: calling convention coverage shown here is narrow and specialized; most semantics are delegated to included files, so this file is mainly the composition layer.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600AsmPrinter.cpp`
- Purpose: emits R600 machine functions as assembly/object code plus `.AMDGPU.config` program info records.
- Important symbols: `createR600AsmPrinterPass`, `R600AsmPrinter::EmitProgramInfoR600`, `runOnMachineFunction`.
- Dependencies: `R600MachineFunctionInfo`, `R600Subtarget`, `R600RegisterInfo`, `R600Defines.h` register/config macros, ELF section helpers, `AsmPrinter`.
- Integration role: final lowering step for R600 machine code, responsible for shader resource register records, LDS allocation records for compute shaders, function alignment, and optional verbose comments.
- Risks/study notes: register scanning infers `MaxGPR` by raw hardware index and ignores >127; config register choice depends on both generation and calling convention; output is section-sensitive (`.AMDGPU.config`, optional `.AMDGPU.csdata`).

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600AsmPrinter.h`
- Purpose: declares the R600 assembly printer class.
- Important symbols: overrides `runOnMachineFunction`, `emitInstruction`, `lowerConstant`, and private `EmitProgramInfoR600`.
- Dependencies: `llvm/CodeGen/AsmPrinter.h`.
- Integration role: interface binding between generic asm-printer infrastructure and R600-specific emission rules, including custom constant lowering for `addrspacecast`.
- Risks/study notes: comments note that `emitInstruction` is implemented elsewhere (`AMDGPUMCInstLower.cpp`), so behavior is split across files.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600ClauseMergePass.cpp`
- Purpose: merges adjacent R600 ALU clause markers (`CF_ALU`, `CF_ALU_PUSH_BEFORE`) after conservative clause marking.
- Important symbols: `isCFAlu`, `getCFAluSize`, `isCFAluEnabled`, `cleanPotentialDisabledCFAlu`, `mergeIfPossible`, `runOnMachineFunction`.
- Dependencies: `R600InstrInfo` operand-name lookup (`OpName::COUNT`, `Enabled`, KCACHE fields), subtarget max-ALU-per-clause limit, LLVM machine pass framework.
- Integration role: optimization/cleanup pass between clause marking and later finalization, reducing redundant control-flow ALU clause boundaries when KCache and instruction-count constraints allow.
- Risks/study notes: merge legality is tied to KCache bank/line compatibility and clause size; disabled markers produced by if-conversion are special-cased; `CF_ALU_PUSH_BEFORE` is intentionally not merged into earlier clauses.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600ControlFlowFinalizer.cpp`
- Purpose: lowers R600 control-flow pseudos into hardware CF instructions, computes relative addresses, emits fetch/ALU clause records, manages loop/if stacks, and computes `CFStackSize`.
- Important symbols: `CFStack` helper with entry/sub-entry accounting and workaround logic; `R600ControlFlowFinalizer` methods `MakeFetchClause`, `MakeALUClause`, `EmitFetchClause`, `EmitALUClause`, `CounterPropagateAddr`, and the main `runOnMachineFunction`.
- Dependencies: `R600InstrInfo`, `R600RegisterInfo`, `R600MachineFunctionInfo`, subtarget generation/wavefront bug flags, hardware CF opcodes from `R600MCTargetDesc`.
- Integration role: late structural pass that turns pseudo control flow and clause grouping into the exact R600 CF instruction stream expected by the assembler/emitter.
- Risks/study notes: this is one of the most stateful files in the subset. Correctness depends on stack accounting, architecture-specific bug workarounds, clause-size assumptions, and address propagation. The pass mutates instruction order and erases pseudos aggressively.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600Defines.h`
- Purpose: central macro/enum header for R600 operand flags, instruction TSFlags, register encoding helpers, operand-name enums, and hardware config-register bitfield macros.
- Important symbols: `MO_FLAG_*`, `GET_FLAG_OPERAND_IDX`, `R600_InstFlag::TIF`, `HAS_NATIVE_OPERANDS`, `HW_REG_MASK`, `HW_CHAN_SHIFT`, `IS_VTX`, `IS_TEX`, `OpName::VecOps`, and config-register macros like `S_NUM_GPRS`, `S_STACK_SIZE`, `S_02880C_KILL_ENABLE`.
- Dependencies: used pervasively by R600 printer/emitter/passes.
- Integration role: shared low-level contract for decoding TSFlags, register encoding layout, and packing shader-config values.
- Risks/study notes: macro-heavy interface means misuse is easy and type safety is low; several later files rely on exact operand index conventions defined here.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600EmitClauseMarkers.cpp`
- Purpose: inserts `CF_ALU` / `CF_ALU_PUSH_BEFORE` markers around ALU instruction groups for R600 hardware clause formation.
- Important symbols: `OccupiedDwords`, `isALU`, `getAccessedBankLine`, `SubstituteKCacheBank`, `canClauseLocalKillFitInClause`, `MakeALUClause`, `runOnMachineFunction`.
- Dependencies: `R600InstrInfo`, `R600Defines.h`, subtarget clause limits, KCache bank/line encoding assumptions, machine-pass infrastructure.
- Integration role: early clause-formation pass that prepares ALU instructions for later merging/finalization and pre-assigns KCache references into `KC0`/`KC1` register classes.
- Risks/study notes: clause sizing counts literals and expanded LDS-return instructions, so logical instruction count differs from machine clause occupancy; KCache substitution both checks legality and rewrites source registers; the pass assumes kill flags and local-register liveness patterns that later passes must preserve.
