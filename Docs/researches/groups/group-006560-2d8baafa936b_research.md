## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVInstructionSelector.cpp`
- Purpose: GlobalISel instruction selector for RISC-V. It bridges legalized generic MIR (`G_*`) to concrete RISC-V opcodes/pseudos, mixing TableGen-generated matching (`RISCVGenGlobalISel.inc`) with a substantial set of custom C++ selectors.
- Important symbols: `RISCVInstructionSelector`, `select`, `preISelLower`, `materializeImm`, `selectAddr`, `selectIntrinsic*`, `selectExtractSubvector`, `selectInsertSubVector`, `emitFence`, and many `ComplexRendererFns` helpers used by TableGen patterns. `MaxRecursionDepth` limits recursive user analysis in `hasAllNBitUsers`.
- Dependencies: tightly coupled to `RISCVSubtarget`, `RISCVInstrInfo`, `RISCVRegisterInfo`, `RISCVRegisterBankInfo`, `RISCVMatInt`, `GISelValueTracking`, and generated GlobalISel tables. Vector lowering depends on RVV pseudo lookup helpers such as `getVLEPseudo`, `getVLXPseudo`, `getVSXPseudo`.
- Integration role: runs after legalizer/combiner phases to finalize MIR into target opcodes. It also performs late canonicalizations that SelectionDAG historically handled, such as immediate materialization, branch compare folding, address materialization by code model/PIC mode, fence emission, and lowering RVV intrinsics to pseudos recognized later by vsetvli insertion / expansion passes.
- Risks: this file carries a lot of target semantics in ad hoc logic. Notable risk areas are recursion-sensitive demanded-bits reasoning, RV32/RV64 split behavior, code-model-specific address lowering, pointer-to-int rewrites in `preISelLower`, and manual vector intrinsic operand indexing (`CurOp`) which is easy to break when intrinsic signatures evolve.
- Study notes: the most consequential paths are `select`, `selectAddr`, `materializeImm`, and the RVV intrinsic cases. The custom renderers and match helpers show which pre-isel patterns TableGen expects. The `selectLoad/Store` path is also important because it decides between Zalasr atomics, regular reg+imm forms, and address folding.

## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVLegalizerInfo.cpp`
- Purpose: declares the legality lattice and custom legalization behavior for RISC-V GlobalISel. This is where generic MIR types/opcodes become either legal, widened, lowered, libcalls, or custom-expanded.
- Important symbols/configuration: `RISCVLegalizerInfo` constructor builds action tables with `getActionDefinitionsBuilder`. Key predicates are `typeIsLegalIntOrFPVec`, `typeIsLegalBoolVec`, and `typeIsLegalPtrVec`, all gated by RVV capability. `sXLen`, `p0`, and many scalable vector `LLT`s encode the core type model.
- Dependencies: `RISCVSubtarget` feature bits drive almost every decision: `Zbb`, `Zba`, `Zfa`, `Zfh`, `V`, `D`, `M`, `A`, `Zmmul`, `ELen`, `XLen`, unaligned memory support, and constant-pool heuristics. Uses `RISCVMatInt`, `RISCVMachineFunctionInfo`, `RISCVVIntrinsicsTable`, `MachineJumpTableInfo`, and `LegalizerHelper`.
- Integration role: this is the policy engine before instruction selection. It custom-legalizes RV32 “W” forms, RVV mask/vector operations, `va_start`, jump tables, vscale, splats, subvector ops, unaligned scalable-vector loads/stores, and constant-pool decisions. It also ensures RVV intrinsics’ scalar operands are widened to `XLEN`.
- Risks: the constructor encodes a very large amount of feature/type cross-product logic, so regressions tend to come from subtle legality gaps rather than isolated functions. Custom vector legalization is especially delicate: mask vectors are bitcast/zext-shuffled through i8 equivalents, and LMUL/M1 assumptions in subvector code can break if type coverage expands.
- Study notes: first read the constructor to understand legal types and fallback strategy, then `legalizeCustom`, then RVV helpers like `legalizeSplatVector`, `legalizeExtractSubvector`, and `legalizeInsertSubvector`. `shouldBeInConstantPool` is also important because it decides whether instruction selection or constant-pool lowering owns large immediates.

## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVLegalizerInfo.h`
- Purpose: declaration surface for the RISC-V legalizer.
- Important symbols: `RISCVLegalizerInfo` stores `STI`, `XLen`, and `sXLen`; overrides `legalizeCustom` and `legalizeIntrinsic`; declares helper entry points for BRJT, va_start, vscale, extension lowering, splats, subvectors, and load/store legalization.
- Dependencies: inherits `LegalizerInfo`; helper signatures expose dependence on `LegalizerHelper`, `MachineIRBuilder`, `GISelChangeObserver`, and `RISCVSubtarget`.
- Integration role: defines the contract consumed by the GlobalISel pipeline and by `RISCVSubtarget::getLegalizerInfo()`.
- Risks: header/implementation drift is visible already: `legalizeShlAshrLshr` is declared but not implemented/used in the visible `.cpp`, suggesting stale API surface or a removed refactor.
- Study notes: use this file as the map of custom legalization responsibilities; nearly every private helper corresponds to a nontrivial expansion path in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVO0PreLegalizerCombiner.cpp`
- Purpose: O0-only pre-legalizer generic combiner pass for RISC-V.
- Important symbols: `RISCVO0PreLegalizerCombinerImpl` derives from `Combiner`; actual pattern logic is generated by `RISCVGenO0PreLegalizeGICombiner.inc`. Pass wrapper is `RISCVO0PreLegalizerCombiner`.
- Dependencies: uses `CombinerHelper`, `GISelValueTracking`, and generated matcher infrastructure. It preserves CFG and requests SelectionDAG fallback analysis usage.
- Integration role: runs before legalization at `-O0`, with `AllowIllegalOps=true`, `ShouldLegalizeIllegal=false`, `EnableOpt=false`, and `MaxIterations=1`. This makes it a compile-time-friendly cleanup pass rather than an optimization pass.
- Risks: because most logic is generated and fixed-point iteration is disabled, missed combines are expected by design. Any custom rules here must be safe on illegal MIR and must not assume later iteration will revisit newly exposed patterns.
- Study notes: the main value is the pass configuration rather than the handwritten code. To understand actual transforms, inspect the generated `RISCVGenO0PreLegalizeGICombiner.inc` in the build output/source generation pipeline.

## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVPostLegalizerCombiner.cpp`
- Purpose: post-legalization combiner that preserves legality and performs late MIR simplifications.
- Important symbols: custom handwritten fold `matchFoldFPZeroStore` / `applyFoldFPZeroStore`; `RISCVPostLegalizerCombinerImpl`; generated rules from `RISCVGenPostLegalizeGICombiner.inc`.
- Dependencies: requires `TargetPassConfig`, `GISelValueTracking`, dominator tree, and GISel CSE. `CombinerHelper` is instantiated in post-legalize mode with MDT and legalizer info available.
- Integration role: runs only after legalization (`assert(hasLegalized())`). It enables optimization based on target opt level and skip-function checks, so this is the main legal MIR cleanup stage before instruction selection.
- Risks: the zero-store fold relies on substituting FP `+0.0` with integer zero in a store source, which is correct for bit-pattern zero but only after checking subtarget FP extension support and register type size. As with other generated combiners, legality preservation is mandatory.
- Study notes: the handwritten fold is the only visible semantic transform here and shows the style of late target-aware combines. Generated combiner rules likely handle the bulk of RVV/RV64 legality-preserving simplifications.

## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVPreLegalizerCombiner.cpp`
- Purpose: main pre-legalizer combiner for optimized builds.
- Important symbols: `RISCVPreLegalizerCombinerImpl`, pass wrapper `RISCVPreLegalizerCombiner`, generated rules from `RISCVGenPreLegalizeGICombiner.inc`.
- Dependencies: `TargetPassConfig`, GISel CSE, value tracking, dominator tree, and legalizer info. `CombinerHelper` is built in pre-legalize mode.
- Integration role: first generic combine stage for RISC-V, before legalization. It explicitly enables CSE, single-pass observation, full DCE, and only one iteration to trade off compile time against exhaustive saturation.
- Risks: pre-legalize combines operate on illegal MIR, so patterns must avoid assuming final types/register classes. Single-pass mode plus `MaxIterations=1` means ordering effects matter more than in iterative combiners.
- Study notes: this file is mostly pass plumbing. The important behavioral knobs are `EnableFullDCE = true`, `ObserverLvl = SinglePass`, and generated rule use. Compare against the O0 combiner to see which analyses/optimizations are intentionally disabled there.

## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVRegisterBankInfo.cpp`
- Purpose: RISC-V GlobalISel register-bank assignment logic for GPR, FPR, and vector banks.
- Important symbols/configuration: static `PartMappings`/`ValueMappings` define bank/size combinations; `getInstrMapping` is the core dispatcher; helpers `hasFPConstraints`, `onlyUsesFP`, `onlyDefinesFP`, and `anyUseOnlyUseFP` infer FP bank pressure from use/def context.
- Dependencies: generated `RISCVGenRegisterBank.inc`, `RISCVSubtarget`, `MachineRegisterInfo`, `TargetRegisterInfo`, and `RISCVVIntrinsicsTable`. Bank decisions depend on `XLen`, D-extension availability, vector type sizes, and opcode semantics.
- Integration role: tells GlobalISel which bank each generic operand/result should inhabit before selection. It contains many target-specific heuristics: map scalar FP-like ops to FPR, prefer FPR64 for RV32 64-bit scalar loads/stores/merge/unmerge/splat, and map RVV values to `VRB` by minimum known size/LMUL bucket.
- Risks: heuristics infer floating-point intent from surrounding uses/defs, which is pragmatic but not structurally guaranteed. That can create brittle behavior around copies/bitcasts or newly added opcodes. Vector bank mapping only supports fixed buckets up to 512 bits here, so future RVV type growth may need new mappings.
- Study notes: `getInstrMapping` is the central study target. The default case maps scalars to GPR unless the opcode/type explicitly suggests FPR/VRB, so understanding special cases for loads/stores/select/intrinsics explains most bank behavior.

## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVRegisterBankInfo.h`
- Purpose: declaration of the RISC-V register bank info class.
- Important symbols: `RISCVRegisterBankInfo` overrides `getInstrMapping` and `getRegBankFromRegClass`; helper methods define the FP-constraint inference policy.
- Dependencies: includes generated bank declarations from `RISCVGenRegisterBank.inc` and inherits `RegisterBankInfo`.
- Integration role: public interface used by instruction selection, legalizer constraints, and generic bank assignment.
- Risks: comments say `hasFPConstraints` returns true if MI “only uses and defines FPRs”, but implementation includes generic FP opcodes and some copy/use heuristics; readers need the `.cpp` for the real contract.
- Study notes: this header is small but accurately partitions the problem into mapping selection and FP-use inference.

## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVRegisterBanks.td`
- Purpose: TableGen source defining the three register banks exported to GlobalISel.
- Important symbols/configuration: `GPRBRegBank` over `GPR`, `FPRBRegBank` over `FPR64`, `VRBRegBank` over `VRM8`.
- Dependencies: feeds `RISCVGenRegisterBank.inc`, which the C++ bank-info code uses.
- Integration role: the root declarative source for bank generation. The C++ heuristics in `RISCVRegisterBankInfo.cpp` assume exactly these banks exist.
- Risks: `FPRB` is declared over `FPR64`, while the C++ side still maps 16/32/64-bit FP values into that bank; this is normal for subregister-capable banks but worth remembering when tracing constraints.
- Study notes: minimal file, but it explains why the bank-info implementation talks about only three banks and why vector values all collapse into one `VRB` bank with size-based mappings.

## `sources/llvm-project/llvm/lib/Target/RISCV/MCA/CMakeLists.txt`
- Purpose: build rule for the RISC-V llvm-mca support library `LLVMRISCVTargetMCA`.
- Important symbols/configuration: only source listed is `RISCVCustomBehaviour.cpp`; linked components include `MCA`, `MC`, `MCParser`, `RISCVDesc`, `RISCVInfo`, `Support`, and `TargetParser`.
- Dependencies: shows MCA support sits on top of MC-layer target description rather than CodeGen.
- Integration role: adds the MCA helper library into the `RISCV` component.
- Risks: narrow source list means nearly all MCA behavior is centralized in `RISCVCustomBehaviour.cpp`; missing sources here would silently exclude support at build time.
- Study notes: useful for locating linkage boundaries: MCA support depends on descriptor/info libraries, not the GlobalISel backend.

## `sources/llvm-project/llvm/lib/Target/RISCV/MCA/RISCVCustomBehaviour.cpp`
- Purpose: llvm-mca target-specific instrumentation and scheduling-class override logic for RISC-V, especially RVV instructions whose effective scheduling depends on `vsetvli` state.
- Important symbols: `RISCVLMULInstrument`, `RISCVSEWInstrument`, `RISCVInstrumentManager`, `createInstruments`, `getSchedClassID`, `getEEWAndEMUL`, and `VXMemOpInfo` generated table lookup.
- Dependencies: `RISCVGenSearchableTables.inc`, `RISCVVType`, target registry, debug logging, and MC-layer opcode metadata. It interprets `VSETVLI/VSETIVLI` operands to synthesize per-stream instruments that later specialize scheduling.
- Integration role: when llvm-mca sees `vsetvli`, it records LMUL/SEW instruments; later vector op scheduling can be redirected from base opcode sched classes to the correct RVV pseudo sched class based on LMUL/SEW/EEW/EMUL. This compensates for schedule distinctions not encoded directly in plain MC instructions.
- Risks: comments and predicates are slightly inconsistent: `isDataValid` comments say “Return true if not one of the valid ... strings” while the implementation returns true for valid strings. More importantly, correctness depends on exhaustive opcode classification for RVV memory forms and exact pseudo lookup coverage; new vector opcodes must be added here or MCA will under-model them.
- Study notes: `createInstruments` plus `getSchedClassID` is the key flow. Pay attention to indexed-memory handling via `getVXMemOpInfo` and inverse-pseudo lookup via `RISCVVInversePseudosTable`.

## `sources/llvm-project/llvm/lib/Target/RISCV/MCA/RISCVCustomBehaviour.h`
- Purpose: declares the llvm-mca RISC-V instrument types and instrument manager.
- Important symbols: `RISCVLMULInstrument`, `RISCVSEWInstrument`, and `RISCVInstrumentManager` with overrides for instrument support/creation, auto-instrument extraction from `MCInst`, and sched-class override.
- Dependencies: MC instruction types and MCA `CustomBehaviour` APIs.
- Integration role: defines the public MCA-side extension points used during target registration in the `.cpp`.
- Risks: the API exposes target-specific instruments as stringly-typed descriptors/data, so callers and tests need exact descriptor/data spelling (`RISCV-LMUL`, `RISCV-SEW`, `M1`, `E32`, etc.).
- Study notes: this header is small; the real semantics live in the `.cpp`, but the override points here describe the full MCA customization surface.

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/CMakeLists.txt`
- Purpose: build rule for the RISC-V MC target-description library `LLVMRISCVDesc`.
- Important symbols/configuration: compiles assembler backend, object writers, MC expression/object-file support, instruction printer/emitter, constant materialization support, and target streamer code. Links `BinaryFormat`, `MC`, `RISCVInfo`, `Support`, `TargetParser`.
- Dependencies: this is the central MC-layer aggregation point beneath assembler/disassembler/MCA users.
- Integration role: packages the descriptor layer into the `RISCV` component.
- Risks: `RISCVMatInt.cpp` being part of MCDesc highlights that immediate-materialization knowledge is shared between MC and CodeGen; changes there can ripple broadly.
- Study notes: useful as an architectural index for where MC-level behavior lives versus CodeGen/GISel.

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVAsmBackend.cpp`
- Purpose: assembler backend for RISC-V ELF/Mach-O, handling fixup metadata, relaxation, relocation emission, alignment/DWARF relaxation, NOP emission, and object-writer selection.
- Important symbols/configuration: hidden flags `riscv-uleb128-reloc` and `riscv-align-rvc`; `getFixupKindInfo`; `fixupNeedsRelaxationAdvanced`; `getRelaxedOpcode`; `relaxInstruction`; `relaxAlign`; `relaxDwarfLineAddr`; `relaxDwarfCFA`; `evaluateFixup`; `addReloc`; `applyFixup`; `DarwinRISCVAsmBackend`.
- Dependencies: `RISCVFixupKinds`, ELF relocation tables, `RISCVRVC::uncompress`, MC fragment/fixup/object-writer APIs, target features like `FeatureExactAssembly`, vendor extensions (`Xqcilb`, `Xqcili`), and many RISC-V relocation encodings.
- Integration role: this is the MC layer that turns encoded instructions plus symbolic expressions into correct relocations/relaxed encodings. It also injects RISC-V-specific relocations such as `R_RISCV_RELAX`, `R_RISCV_ALIGN`, vendor relocations, and `%pcrel_hi/%pcrel_lo` pairing behavior.
- Risks: this file is high stakes. Range checks, bitfield packing in `adjustFixupValue`, and relaxation transitions must exactly match ISA/ABI specs. The logic around linker relaxation, subsection layout order, PC-relative resolution, vendor relocations, and Mach-O divergence is easy to regress. Several compressed/vendor cases are subtle and extension-gated.
- Study notes: the critical path is `evaluateFixup -> addReloc -> applyFixup`, with `getRelaxedOpcode/relaxInstruction` handling branch/jump expansion. `adjustFixupValue` is the authoritative encoding map for many relocation/fixup forms.

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVAsmBackend.h`
- Purpose: declaration of the RISC-V assembler backend.
- Important symbols: `RISCVAsmBackend` state (`STI`, `OSABI`, `Is64Bit`, `TargetOptions`, `PCRelTemp`, `VendorSymbols`) and overrides for fixup evaluation/application, relocation emission, relaxation, DWARF/LEB handling, NOP writing, and object-writer creation.
- Dependencies: MC backend APIs plus RISC-V base/fixup descriptors.
- Integration role: defines the shared base for ELF and Darwin RISC-V asm backends; Darwin specializes relocation behavior in the `.cpp`.
- Risks: `VendorSymbols` and `PCRelTemp` show backend-local mutable state, so backend methods depend on careful fragment/symbol lifetime assumptions.
- Study notes: the header usefully groups responsibilities: fixups/relocs, relaxation, DWARF helpers, object writing.

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVBaseInfo.cpp`
- Purpose: shared MC/backend utility implementation for RISC-V feature validation, ABI selection, generated searchable tables, compression/uncompression helpers, floating-point immediate lookup, and some printing helpers.
- Important symbols: searchable-table namespaces (`RISCVSysReg`, `RISCVInsnOpcode`, `RISCVVInversePseudosTable`, RVV pseudo tables), `RISCVABI::computeTargetABI/getTargetABI/getBPReg/getSCSPReg`, `RISCVFeatures::validate/parseFeatureBits`, `RISCVRVC::compress/uncompress`, `RISCVLoadFPImm::getLoadFPImm/getFPImm`, and `RISCVZC::printRegList`.
- Dependencies: `RISCVInstrInfo.h`, generated tables from `RISCVGenSearchableTables.inc` and `RISCVGenCompressInstEmitter.inc`, `RISCVISAInfo`, target parser, MC layer, and `APFloat/APInt`.
- Integration role: shared utility layer used across assembler, backend, and analysis code. The inverse-pseudo and segment tables are especially important for RVV consumers like MCA and instruction selection. ABI computation enforces feature/ABI compatibility early.
- Risks: this file mixes policy and lookup tables. ABI validation contains fatal usage rules for `E`/`D` combinations and default ABI inference; changes here affect user-visible diagnostics. `RISCVLoadFPImm` relies on a compact hardcoded table for legal immediate encodings and is correctness-sensitive.
- Study notes: read this as foundational target metadata glue. The generated table namespaces are central to many other files in this work item, and `RISCVFeatures::validate` plus ABI logic explain several later feature assumptions.
