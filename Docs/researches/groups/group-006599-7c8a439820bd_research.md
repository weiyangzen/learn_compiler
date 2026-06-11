## `sources/llvm-project/llvm/lib/Target/VE/VE.h`
Purpose: top-level VE backend interface plus shared inline helpers for condition codes, rounding modes, special immediates, and vector-width constants.

Important symbols/configuration:
- Pass/entry declarations: `createVEISelDag`, `createLVLGenPass`, `initializeVEAsmPrinterPass`, `initializeVEDAGToDAGISelLegacyPass`, `LowerVEMachineInstrToMCInst`.
- Condition code enum `VECC::CondCode` and rounding enum `VERD::RoundingMode` must stay synchronized with `.td` definitions.
- Conversion helpers: `VECondCodeToString`, `stringToVEICondCode`, `stringToVEFCondCode`, `VECondCodeToVal`, `VEValToCondCode`, `VERDToString`, `stringToVERD`, `VERDToVal`, `VEValToRD`.
- Immediate helpers encode/decode VE “MImm” bitstream immediates: `isMImmVal`, `val2MImm`, `mimm2Val`, `M0`, `M1`.
- Architectural constants: `StandardVectorWidth = 256`, `PackedVectorWidth = 512`.

Dependencies/integration:
- Used by lowering, selection, frame lowering, and asm emission for shared ABI/encoding rules.
- Pulls in `VEMCTargetDesc.h`, `TargetMachine.h`, `StringSwitch`, and `ErrorHandling`.

Risks/study notes:
- Many helpers `llvm_unreachable` on invalid values; callers must validate earlier.
- Integer/floating condition codes intentionally reuse textual mnemonics but map to different enum spaces and value encodings.
- `MImm` support is tightly tied to VE instruction encoding semantics; mistakes here affect instruction selection and immediate materialization broadly.

## `sources/llvm-project/llvm/lib/Target/VE/VE.td`
Purpose: root TableGen description for the VE target, wiring together registers, calling convention, instruction descriptions, parser/writer, processor model, and subtarget feature exposure.

Important symbols/configuration:
- Feature flag: `FeatureEnableVPU` sets `EnableVPU`.
- Includes core target pieces: `VERegisterInfo.td`, `VECallingConv.td`, `VEInstrInfo.td`.
- `defm : RemapAllTargetPseudoPointerOperands<ve_ptr_rc>;` applies pointer pseudo remapping.
- `VEAsmParser` enables duplicate register names and alternate names.
- Processor model: only `"generic"` with `[FeatureEnableVPU]`.
- `VEAsmWriter` uses `InstPrinter`, `PassSubtarget = 1`.
- `VE : Target` binds instruction set, parsers, writers, and register renaming support.

Dependencies/integration:
- Central TableGen entrypoint; generated code feeds instruction selector, asm parser/printer, register classes, and calling convention tables.

Risks/study notes:
- VPU is enabled on the only declared processor here; code paths may assume vector support more broadly than a future no-VPU processor would allow.
- Parser accepts duplicate register names intentionally, so name-resolution behavior matters for diagnostics and asm compatibility.

## `sources/llvm-project/llvm/lib/Target/VE/VEAsmPrinter.cpp`
Purpose: lowers VE `MachineInstr` to emitted MC instructions / GAS syntax, including expansion of VE pseudos for GOT/PLT/TLS addressing.

Important symbols/configuration:
- `VEAsmPrinter` extends `AsmPrinter`.
- Pseudo lowerers: `lowerGETGOTAndEmitMCInsts`, `lowerGETFunPLTAndEmitMCInsts`, `lowerGETTLSAddrAndEmitMCInsts`.
- Helper emitters synthesize real MC instructions: `emitSIC`, `emitBSIC`, `emitLEAzzi`, `emitLEASLzzi`, `emitLEAzii`, `emitLEASLrri`, `emitANDrm`, `emitHiLo`.
- `emitInstruction` intercepts `DBG_VALUE`, `VE::GETGOT`, `VE::GETFUNPLT`, `VE::GETTLSADDR`, otherwise lowers bundled instructions with `LowerVEMachineInstrToMCInst`.
- Inline asm support: `PrintAsmOperand`, `PrintAsmMemoryOperand`.

Dependencies/integration:
- Depends on `VE.h`, `VEInstrInfo.h`, MC target streamer/printer types, relocation specifiers (`VE::Specifier`), and `TargetOpcode`.
- Bridges SelectionDAG/MIR pseudos to exact relocation-bearing MC expressions.

Risks/study notes:
- PIC/non-PIC sequences are encoded manually; relocation kind mistakes here would break linkage rather than type-checking.
- Several operand kinds are explicitly unsupported (`MBB`, constant pool in some pseudo paths).
- `PrintAsmOperand` and `printOperand` only handle registers/immediates in this file; other operand kinds must be handled elsewhere or avoided.

## `sources/llvm-project/llvm/lib/Target/VE/VECallingConv.td`
Purpose: declarative VE ABI calling-convention rules for arguments, returns, fastcc vector passing, and callee-saved register sets.

Important symbols/configuration:
- `CC_VE_C_Stack`: stack-only fallback, with `f128` forced to 16-byte aligned stack units.
- `CC_VE_C`: standard ABI v2.1; promotes small ints to `i64`, bitcasts `f32` to padded `i64`, uses `SX0..SX7` for scalar args, `Q0..Q3` with shadows for `f128`.
- `CC_VE2`: vararg/non-prototyped calls passed via stack.
- `RetCC_VE_C`: matching return rules.
- `CC_VE_Fast` / `RetCC_VE_Fast`: vector/mask registers (`V0..V7`, `VM1..VM7`, `VMP1..VMP3`) for fastcc, delegate scalars to standard CC.
- Callee-saved sets: `CSR`, `CSR_NoRegs`, `CSR_preserve_all`.

Dependencies/integration:
- Consumed by generated calling-convention code included from `VEGenCallingConv.inc`, and by lowering in `VEISelLowering.cpp`.

Risks/study notes:
- `f32` ABI packing into high 32 bits of an `i64` is non-obvious and mirrored manually in lowering code.
- Shadow-register choices for `f128` are deliberate to avoid allocator behavior noted in comments.
- Fastcc vector ABI is backend-specific and partly conditional by comment only (`TODO` for packed mode).

## `sources/llvm-project/llvm/lib/Target/VE/VECustomDAG.cpp`
Purpose: implementation of VE vector/VVP SelectionDAG helper logic, especially packed-vs-normal vector handling, AVL/mask metadata, vector memory/reduction helpers, and DAG construction utilities.

Important symbols/configuration:
- Type helpers: `isPackedVectorType`, `splitVectorType`, `getLegalVectorType`, `getTypePacking`, `isMaskType`.
- Opcode classification/mapping: `getVVPOpcode`, `supportsPackedMode`, `isPackingSupportOpcode`, `isVVPOrVEC`, `isVVPUnaryOp`, `isVVPBinaryOp`, `isVVPReductionOp`.
- AVL/mask plumbing: `getAVLPos`, `getMaskPos`, `isLegalAVL`, `getNodeAVL`, `getNodeMask`, `getAnnotatedNodeAVL`.
- Node-property extractors: `getNodeChain`, `getMemoryPtr`, `getIdiomaticVectorType`, `getLoadStoreStride`, `getGatherScatterIndex/Scale`, `getStoredValue`, `getNodePassthru`.
- `VECustomDAG` methods build/legalize broadcasts, constant masks, packing/unpacking, split masks/strides/addresses, and reduction nodes.

Dependencies/integration:
- Depends on `VECustomDAG.h`, `VESelectionDAGInfo.h`, VEISD/VVP opcode sets from `VVPNodes.def`, and `SelectionDAG` APIs.
- Central utility layer for `VEISelLowering` vector legalization and packed-mode lowering.

Risks/study notes:
- Packed-mode legalization depends on the invariant that legal AVLs are wrapped in `VEISD::LEGALAVL`; violating that breaks later assumptions.
- Several helpers silently return empty `SDValue`/`nullopt`, so callers must branch carefully.
- Mask reductions are explicitly unimplemented in `getLegalReductionOpVVP` (`assert(!IsMaskReduction)`).

## `sources/llvm-project/llvm/lib/Target/VE/VECustomDAG.h`
Purpose: public helper API for VE-specific SelectionDAG construction and vector legalization.

Important symbols/configuration:
- Declares all classifier helpers from the `.cpp`.
- Documents VE’s two-stage vector lowering model:
  1. VP/standard vector nodes lowered to VVP nodes with mask + AVL.
  2. VVP legalized so AVL counts 64-bit chunks, wrapped in `LEGALAVL`.
- Defines `Packing` (`Normal`, `Dense`), `PackElem` (`Lo`, `Hi`), and `VETargetMasks`.
- `VECustomDAG` wraps `SelectionDAG` and `SDLoc`, providing typed `getNode` overloads, mask/broadcast builders, packing helpers, split-address helpers, and reduction builder.

Dependencies/integration:
- Includes `VE.h`, `VEISelLowering.h`, `SelectionDAG.h`, `TargetLowering.h`.
- Shared utility abstraction used from lowering/legalization code.

Risks/study notes:
- This header codifies backend invariants in comments; it is the clearest place to understand why packed vectors require AVL reinterpretation.
- `PackElem` comments imply bit-lane semantics that matter for packed 32-bit element handling elsewhere.

## `sources/llvm-project/llvm/lib/Target/VE/VEFrameLowering.cpp`
Purpose: VE stack-frame implementation covering prologue/epilogue, reserved call frame behavior, stack extension pseudos, frame-index addressing, and leaf-procedure classification.

Important symbols/configuration:
- Constructor sets downward-growing stack, 16-byte alignment.
- `emitPrologueInsns` / `emitEpilogueInsns` save/restore ABI-mandated frame slots for `%fp`, `%lr`, `%got`, `%plt`, `%s17`.
- `emitSPAdjustment` chooses small-immediate/add, 32-bit `lea`, or 64-bit synthesized sequence; optional runtime alignment masking uses `M1`.
- `emitSPExtend` inserts `EXTEND_STACK` and guard pseudo for later post-RA expansion.
- `emitPrologue` computes adjusted stack size, handles leaf-vs-nonleaf behavior, optional FP/BP setup, and extension.
- `emitEpilogue`, `eliminateCallFramePseudoInstr`, `getFrameIndexReference`, `hasFPImpl`, `hasBP`, `hasGOT`, `isLeafProc`, `determineCalleeSaves`.

Dependencies/integration:
- Depends on `VEInstrInfo`, `VEMachineFunctionInfo`, `VESubtarget`, frame/register info, and ABI register numbers from `VE`.
- Shapes final stack layout expected by call lowering, register spilling, and exception machinery.

Risks/study notes:
- Leaf-procedure classification is stricter than “no calls”: use of `%sp`, callee-saved regs, or frame pointer disables leaf handling.
- Dynamic-allocation + realignment combinations can hard-fail (`report_fatal_error`) if unsupported.
- Stack extension relies on later pass expansion; the pseudo sequence ordering is part of the contract.

## `sources/llvm-project/llvm/lib/Target/VE/VEFrameLowering.h`
Purpose: declaration of VE frame-lowering behavior and fixed spill-slot layout.

Important symbols/configuration:
- Declares prologue/epilogue emission, call-frame elimination, `hasBP`, `hasGOT`, reserved call frame policy, callee-save determination, and frame-index reference resolution.
- `hasReservedCallFrame()` always returns `true`.
- `getCalleeSavedSpillSlots` hardcodes ABI spill offsets for `SX17..SX33`.
- Private helpers: `isLeafProc`, `emitSPAdjustment`, `emitSPExtend`.

Dependencies/integration:
- Exposes frame-lowering services to generic LLVM codegen and VE backend components.

Risks/study notes:
- Spill-slot offsets are ABI-sensitive constants; any stack-layout change must remain consistent with `.cpp` comments and save/restore code.
- The reserved call frame policy explains why call-frame pseudo handling is mostly a no-op.

## `sources/llvm-project/llvm/lib/Target/VE/VEISelDAGToDAG.cpp`
Purpose: VE DAG-to-DAG instruction selector, primarily addressing-mode matching plus a few late node rewrites.

Important symbols/configuration:
- `VEDAGToDAGISel` caches `VESubtarget` per function.
- Addressing selectors: `selectADDRrri`, `selectADDRrii`, `selectADDRzri`, `selectADDRzii`, `selectADDRri`, `selectADDRzi`.
- Match helpers: `matchADDRrr`, `matchADDRri`.
- `Select` handles:
  - already-selected machine nodes,
  - `VEISD::LEGALAVL` removal,
  - constant all-true mask broadcasts lowering to `VM0` / `VMP0`,
  - `VEISD::GLOBAL_BASE_REG`.
- `SelectInlineAsmMemoryOperand` enforces reg+imm style for asm memory operands.
- Includes generated matcher `VEGenDAGISel.inc`.

Dependencies/integration:
- Consumes custom nodes created by `VEISelLowering`, especially `LEGALAVL`, `GLOBAL_BASE_REG`, and vector mask broadcasts.

Risks/study notes:
- Address matching intentionally rejects target globals/external symbols/TLS addresses so direct-call patterns can take over.
- `OR` is treated as address addition only when `haveNoCommonBitsSet`; this relies on upstream combines preserving that property.
- Late `LEGALAVL` stripping means earlier phases must preserve wrapper semantics until selection.

## `sources/llvm-project/llvm/lib/Target/VE/VEISelLowering.cpp`
Purpose: main VE DAG lowering implementation for calling convention, addresses, stack ops, atomics, TLS, vector/mask/f128 loads and stores, SjLj EH, jump tables, DAG combines, inline asm constraints, and optimization hooks.

Important symbols/configuration:
- Calling convention plumbing via `VEGenCallingConv.inc`, `getReturnCC`, `getParamCC`, `LowerReturn`, `LowerFormalArguments`, `LowerCall`, `CanLowerReturn`.
- Register-class setup and legal-action tables in `initRegisterClasses`, `initSPUActions`, `initVPUActions`.
- Address formation: `withTargetFlags`, `makeHiLoPair`, `makeAddress`, PIC GOT/GOTOFF/GOT-load behavior.
- Custom lowerers for atomics, TLS GD model, `f128` split load/store, mask load/store (`LVM*` / `SVM*` chunked through `i64`), varargs, dynamic stack allocation, SjLj, build/extract/insert vector elements.
- Vector lowering integration: `lowerToVVP`, `legalizeInternalVectorOp`, packed split/legalization entrypoints are declared and dispatched here.
- DAG combines: `combineSelect`, `combineSelectCC`, `combineTRUNCATE`.
- Jump table support includes PIC custom encoding and relocation base calculation.

Dependencies/integration:
- Core backend nexus; depends on `VEISelLowering.h`, `VECustomDAG`, `VEInstrBuilder`, `VEMachineFunctionInfo`, `VERegisterInfo`, `VESelectionDAGInfo`, and many LLVM codegen subsystems.
- Feeds custom nodes to instruction selection and emits custom inserter pseudos consumed later in MIR.

Risks/study notes:
- Many ABI details are manually mirrored here: `f32` packed into `i64`, reserved argument area, vararg offsets, TLS call sequence.
- `prepareSymbol` appears to ignore its `Symbol` parameter for PIC external calls and emits `addExternalSymbol("abort")` in the `GETFUNPLT` case; that is worth verifying as a potential bug or placeholder.
- Several vector paths are partial: constant-index packed extract/insert optimizations are TODO, some mask/reduction support is absent, and many operations fall back to expansion/custom legalization.
- `lowerLOAD` and `lowerSTORE` intentionally avoid frame-index expansion to defer dependency-sensitive handling to frame-index elimination.

## `sources/llvm-project/llvm/lib/Target/VE/VEISelLowering.h`
Purpose: declaration of VE target-lowering APIs plus small inline helpers for condition-code and immediate encoding decisions.

Important symbols/configuration:
- Inline mappings: `intCondCode2Icc`, `fpCondCode2Fcc`, `getImmVal`, `getFpImmVal`.
- Declares all lowering hooks overridden from `TargetLowering`: calling convention, atomics, custom operations, custom inserter, vector/VVP lowering, DAG combines, asm constraints, and optimization hooks.
- Declares helper entrypoints mirrored in `.cpp`: address creation, TLS lowering, packed vector element operations, jump table customization, symbol/MBB preparation.

Dependencies/integration:
- Public interface between VE backend lowering logic and LLVM core codegen.

Risks/study notes:
- The header shows the breadth of custom behavior: VE is not relying on default lowering for many core areas.
- `getFpImmVal` documents the VE-specific convention that `f32` immediates occupy high 32 bits of a 64-bit immediate form, a recurring backend invariant.

## `sources/llvm-project/llvm/lib/Target/VE/VEInstrBuilder.h`
Purpose: tiny helper for building frame-index-based memory operands with `BuildMI`.

Important symbols/configuration:
- `addFrameReference(const MachineInstrBuilder&, int FI, int Offset = 0, bool ThreeOp = true)`.
- Encodes VE memory operand ordering:
  - three-op form: `FrameIndex, 0, Offset`
  - two-op form: `FrameIndex, Offset`

Dependencies/integration:
- Used in frame lowering and SjLj helpers to keep frame-reference operand construction consistent.

Risks/study notes:
- The helper bakes in operand ordering assumptions from VE memory instruction forms; misuse of `ThreeOp` would silently build malformed MIR.

## `sources/llvm-project/llvm/lib/Target/VE/VEInstrFormats.td`
Purpose: TableGen instruction-format definitions and shared per-instruction encoding metadata for VE.

Important symbols/configuration:
- `InstVE` base sets `Namespace`, `Size = 8`, opcode placement, asm string, pattern, decoder namespace, and custom `TSFlags` packing for vector/VL metadata.
- Documents VE bitfield remapping from ISA documentation to encoded bit positions.
- Defines major instruction formats:
  - `RM`, `RRM`, `RRMHM` for memory/address forms
  - `CF` for control flow
  - `RR`, `RRFENCE` for arithmetic/fence
  - `RVM`, `RV` for vector transfer/vector ops
  - `Pseudo` for codegen-only pseudos
- `VE_Vector`, `VE_VLInUse`, `VE_VLIndex`, `VE_VLWithMask` are packed into `TSFlags`.

Dependencies/integration:
- Underlies `VEInstrInfo.td` instruction definitions and any code interpreting `TSFlags` for vector/VL behavior.

Risks/study notes:
- The `TSFlags` layout is explicitly cross-coupled with `VEInstrInfo.h`; changing bit assignments here requires matching consumer updates.
- `Pseudo` inherits from `InstVE`, so backend passes can still carry VE-specific metadata even for non-emitted instructions.
