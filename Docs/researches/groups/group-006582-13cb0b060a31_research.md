## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVGlobalRegistry.h`
- Purpose: central SPIR-V backend registry for preserving LLVM type/value identity after lowering to GMIR. It maps LLVM `Type`/`Value`/`Function` concepts to SPIR-V `OpType*`, constant, global-variable, and function-definition machine instructions, and tracks per-vreg SPIR-V type assignments.
- Important symbols:
  - `SPIRVGlobalRegistry : public SPIRVIRMapping`: extends generic duplicate tracking with SPIR-V-specific state.
  - `VRegToTypeMap`, `SPIRVToLLVMType`: bidirectional-ish mapping between vregs, SPIR-V type instructions, and original LLVM types.
  - Function/call tracking: `FunctionToInstr`, `FunctionToInstrRev`, `InstrToFunction`, `ForwardCalls` handle function pointers and forward calls.
  - Opaque/untyped pointer recovery: `DeducedElTys`, `DeducedNestedTys`, `AssignPtrTypeInstr`, `FunResPointerTypes`.
  - Mutation/metadata registries: `MutatedAggRet`, `ValueAttrs`, `AliasInstMDMap`, `Reg2GO`.
  - Type creation APIs: `getOrCreateSPIRVType*`, `getOrCreateSPIRVPointerType*`, `getImageType`, `getOrCreateVulkan*`, `getOrCreateOpType*`.
  - Constant/global builders: `buildConstantInt/FP`, `getOrCreateConst*`, `buildGlobalVariable`, `getOrCreateGlobalVariableWithBinding`.
  - Validation/query helpers: `getPointeeType`, `getPointerStorageClass`, `isScalarOrVectorOfType`, `isBitcastCompatible`, `invalidateMachineInstr`.
- Dependencies: relies on `SPIRVIRMapping`, `SPIRVTypeInst`, `SPIRVInstrInfo`, `MachineIRBuilder`, LLVM IR `Type`/`Value`/`Constant`, `TypedPointerType`, and target `DataLayout`.
- Integration role: this is the stateful backbone used by IR translation, instruction selection, and post-lowering validation to ensure unique header/type/constant emission and consistent type recovery across machine functions.
- Risks:
  - Heavy mutable global-like state per module/function; stale entries are possible if `invalidateMachineInstr`/replacement paths are missed.
  - Pointer typing is reconstructed from multiple registries; opaque-pointer edge cases can diverge.
  - `CurMF` context switching is manual and easy to misuse.
  - Many APIs assume exact SPIR-V invariants and return nullable `SPIRVTypeInst`; callers must defend carefully.
- Study notes: read this with the `.cpp` implementation and `SPIRVIRMapping.h`; the most important mental model is “unique SPIR-V definition emission plus late type recovery for opaque pointers and forward references.”

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVIRMapping.h`
- Purpose: generic deduplication/mapping layer for SPIR-V entities that must be unique in module layout, keyed by LLVM IR object/type or existing machine instruction and scoped by `MachineFunction`.
- Important symbols:
  - `SPIRV::to_hash(const MachineInstr*)`: hashes opcode plus non-def operand shape/immediates to detect stale records.
  - `MIHandle`, `IRHandle`, `IRHandleMF`: compact identity tuples for stored defs and lookup keys.
  - `SpecialTypeKind`: discriminates special handles like images, samplers, pipes, explicit-layout types, Vulkan buffers.
  - `ImageAttrs` and `irhandle_*` helpers: canonicalize special SPIR-V type identity.
  - `SPIRVIRMapping::add/find/findMI/erase`: core bidirectional map management between logical identity and defining machine instruction.
- Dependencies: SPIR-V MC enums, `SPIRVUtils::unifyPtrType`, LLVM `DenseMap`, `MachineIRBuilder`, `MachineModuleInfo`.
- Integration role: `SPIRVGlobalRegistry` inherits this to reuse duplicate suppression for `OpType*`, constants, and other globally-placed SPIR-V instructions.
- Risks:
  - Staleness detection is heuristic: hash excludes register operand identities beyond type/immediate shape, so semantic mutations without structural change may not invalidate.
  - Mapping is per `MachineFunction`; cross-function uniqueness is modeled via explicit function scoping, so callers must pass the right MF.
  - `type_has_layout_decoration` only treats structs/arrays specially; any future layout-sensitive type kind must be added.
- Study notes: understand `IRHandle` construction first; most “why did this type get reused/not reused?” questions flow from these handle builders.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVISelLowering.cpp`
- Purpose: implements `SPIRVTargetLowering` behavior plus a large post-lowering validation/fixup pass to keep generated machine SPIR-V type-correct and spec-valid.
- Important symbols/configuration:
  - Constructor sets atomic limits: max atomic width `64`, min cmpxchg width `8`.
  - Calling-convention overrides special-case problematic vectors like `v3i1`/`v3i8`.
  - `getTgtMemIntrinsic` decodes SPIR-V memory/atomic intrinsic operands into `IntrinsicInfo`.
  - Inline asm handling: `getConstraintType`, `getRegForInlineAsmConstraint`.
  - Validation helpers:
    - `typesLogicallyMatch`: recursive structural matching for arrays/structs, used for `OpCopyLogical`.
    - `validatePtrTypes`, `validateAccessChain`, `validateGroupWaitEventsPtr`, `validateLifetimeStart`, `validatePtrUnwrapStructField`.
    - `validateFunCallMachineDef`, `validateFunCall`, `validateForwardCalls` handle argument type mismatches, including forward function defs.
  - `finalizeLowering`: the main walk over all machine instructions inserting `OpBitcast`, rewriting boolean arithmetic/bitwise ops to logical ops, fixing constants, and validating OpenCL extended instructions.
  - `enforcePtrTypeCompatibility` and `insertLogicalCopyOnResult`: alternative fixup path using `OpCopyLogical` when pointee/result types only logically match.
- Dependencies: `SPIRVGlobalRegistry`, `SPIRVInstrInfo`, register bank/info classes, LLVM `TargetLowering`, `MachineIRBuilder`, `Intrinsic::spv_*`, and SPIR-V/OpenCL enum sets.
- Integration role: this is the late legalization layer between generic GlobalISel lowering and final SPIR-V emission, compensating for LLVM opaque pointers and IR forms that are not directly spec-valid in SPIR-V.
- Risks:
  - `finalizeLowering` is a broad mutation pass with many opcode-specific cases; missing a case can silently emit invalid SPIR-V.
  - Some paths assume exact operand numbering and machine opcode layout.
  - `llvm_unreachable` on unsupported logical-copy insertion means structurally-matching-but-unhandled types still hard fail.
  - Commented TODOs show incomplete opaque-pointer and atomic casting support.
- Study notes: read `finalizeLowering` top-to-bottom as the backend’s “spec repair” pass. The boolean-op rewrites and pointer-bitcast insertion are the most behaviorally significant pieces.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVISelLowering.h`
- Purpose: declares SPIR-V target lowering customizations used by SelectionDAG/GlobalISel.
- Important symbols/configuration:
  - `SPIRVTargetLowering : public TargetLowering`.
  - Always reports FMA as preferable via `isFMAFasterThanFMulAndFAdd` to preserve type information.
  - Disables jump tables with `areJTsAllowed = false`.
  - Forces vector index width to `32`.
  - Overrides calling-convention register count/type queries, target memory intrinsic decoding, inline asm constraint handling, final lowering, and atomic expansion decisions.
  - SPIR-V-specific helpers: `enforcePtrTypeCompatibility`, `insertLogicalCopyOnResult`.
  - `getNumRegisters(...)` returns `1` unconditionally, reflecting virtual-ID style register modeling.
- Dependencies: `SPIRVGlobalRegistry.h`, LLVM `TargetLowering`, `SPIRVSubtarget`.
- Integration role: exposes the policy surface consumed by generic LLVM lowering while deferring most SPIR-V-specific correctness repair to the `.cpp` implementation.
- Risks:
  - Several overrides are intentionally non-standard workarounds; future LLVM generic lowering changes could invalidate assumptions.
  - Header comments show type-preservation hacks, so behavior is partly compensatory rather than principled lowering.
- Study notes: small file; use it as an index for what lowering hooks the target actually customizes.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInlineAsmLowering.cpp`
- Purpose: custom inline-asm operand lowering for SPIR-V GlobalISel.
- Important symbols:
  - `SPIRVInlineAsmLowering::lowerAsmOperandForConstraint`.
  - Accepts raw `ConstantInt` and `ConstantFP`.
  - Special-cases `Intrinsic::spv_track_constant`: unwraps tracked constants so inline asm sees the literal operand instead of the intrinsic wrapper.
  - FP constants are emitted directly as `MachineOperand::CreateFPImm`; integer-like constants fall back to base `InlineAsmLowering`.
- Dependencies: `SPIRVInlineAsmLowering.h`, `SPIRVSubtarget.h`, LLVM `IntrinsicInst`, `IntrinsicsSPIRV`.
- Integration role: bridges LLVM inline asm operands to SPIR-V `OpAsmINTEL` lowering, especially when constants are wrapped for SPIR-V-specific tracking.
- Risks:
  - Only constant and `spv_track_constant` forms are handled; other SPIR-V-specific wrappers would fail.
  - No memory/reference-specific lowering logic appears here; that must be handled elsewhere.
- Study notes: pair this with `SPIRVTargetLowering::getConstraintType` and inline-asm opcodes in `SPIRVInstrInfo.td`.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInlineAsmLowering.h`
- Purpose: declaration of SPIR-V inline-asm lowering adapter.
- Important symbols:
  - `class SPIRVInlineAsmLowering : public InlineAsmLowering`.
  - Constructor takes `const SPIRVTargetLowering&`.
  - Overrides `lowerAsmOperandForConstraint(...)`.
- Dependencies: LLVM `InlineAsmLowering`, forward declaration of `SPIRVTargetLowering`.
- Integration role: the target-specific extension point allowing SPIR-V to customize operand conversion for inline assembly.
- Risks: header is thin; behavior is entirely in the `.cpp`, so correctness depends on callers wiring this lowering class into the target pipeline.
- Study notes: minimal API surface; use as declaration context only.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInstrFormats.td`
- Purpose: foundational TableGen instruction-format definitions shared by the SPIR-V target’s opcode descriptions.
- Important symbols/configuration:
  - `StringImm: Operand<i32>` with `PrintMethod = "printStringImm"`.
  - `class Op<...> : Instruction`: common base setting `Namespace = "SPIRV"`, `DecoderNamespace = "SPIRV"`, opcode field `Inst`, operand DAGs, asm string, patterns.
  - `UnknownOp`: pseudo opcode carrier for unrecognized instructions.
  - `Pseudo`: generic pseudo-instruction form with `isPseudo = 1`, `hasSideEffects = 0`.
- Dependencies: LLVM TableGen `Instruction` infrastructure.
- Integration role: all later `.td` opcode records build on these classes; this file defines the common encoding/printing schema for SPIR-V machine instructions.
- Risks:
  - `UnknownOp`/`Pseudo` being opcode `0` means downstream passes must treat them carefully and never emit them as real binary ops.
  - `StringImm` modeled as `i32` implies custom printer/consumer discipline for string payload handling.
- Study notes: read before `SPIRVInstrInfo.td`; it explains the structural conventions behind the very large opcode table.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInstrInfo.cpp`
- Purpose: target instruction-info implementation for opcode classification, branch handling, fast-math/nuw/nsw capability queries, and unusual copy semantics.
- Important symbols:
  - `isConstantInstr`, `isSpecConstantInstr`, `isInlineAsmDefInstr`, `isTypeDeclInstr`, `isDecorationInstr`, `isAliasingInstr`, `isHeaderInstr`: classify SPIR-V machine instructions by module layout role.
  - `canUseFastMathFlags`: permits flags only on selected FP ops; some compare/ext-inst ops require `KHRFloatControls2`.
  - `canUseNSW`, `canUseNUW`: enumerate integer ops allowed to carry LLVM overflow flags.
  - `analyzeBranch`: deliberately returns `true` always to block generic CFG restructuring due to SPIR-V structured control-flow constraints.
  - `removeBranch` and `insertBranch`: minimal unconditional-branch support for tail merging/basic manipulation.
  - `copyPhysReg`: instead of materializing a physical copy, replaces all uses of destination with source in MRI to avoid later undef issues.
- Dependencies: generated `SPIRVGenInstrInfo.inc`, `SPIRVSubtarget`, `MachineIRBuilder`, `MachineBasicBlock`, LLVM MRI APIs.
- Integration role: informs generic codegen passes which SPIR-V instructions belong in header sections, which flags are legal, and how limited CFG edits/copies should behave for this virtual-ID target.
- Risks:
  - `copyPhysReg` is a semantic workaround; broad `replaceRegWith` may have surprising effects if used in unexpected contexts.
  - Branch analysis intentionally disables optimization opportunities to preserve structured control flow.
  - Opcode classification tables must stay synchronized with the ever-growing `.td` instruction set.
- Study notes: `isHeaderInstr` is important for emission ordering; `copyPhysReg` is a notable target-specific hack worth remembering.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInstrInfo.h`
- Purpose: declaration of SPIR-V `TargetInstrInfo` specialization and a small asm-printer comment flag enum.
- Important symbols:
  - `class SPIRVInstrInfo : public SPIRVGenInstrInfo`.
  - Exposes classifier APIs from the `.cpp`.
  - Overrides `analyzeBranch`, `removeBranch`, `insertBranch`, `copyPhysReg`.
  - Holds `const SPIRVRegisterInfo RI`.
  - `namespace SPIRV::AsmComments`: `ASM_PRINTER_WIDTH16`, `ASM_PRINTER_WIDTH64` flags used as `MachineInstr::AsmPrinterFlagTy`.
- Dependencies: `SPIRVRegisterInfo.h`, LLVM `TargetInstrInfo`, generated `SPIRVGenInstrInfo.inc`.
- Integration role: primary instruction-information interface consumed by the backend and generic LLVM passes.
- Risks: comment flag enum is tiny but ABI-sensitive for asm printing behavior; classifier additions require keeping header and implementation aligned.
- Study notes: treat this as the public contract for the behavior implemented in `SPIRVInstrInfo.cpp`.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInstrInfo.td`
- Purpose: the main TableGen source describing SPIR-V machine instructions, operand classes, pseudo ops, and many instruction-selection patterns.
- Important symbols/configuration:
  - Includes `SPIRVInstrFormats.td` and `SPIRVSymbolicOperands.td`.
  - Defines codegen-only pseudo `ASSIGN_TYPE` and maps it to `SPIRVISD::AssignType` via `GINodeEquiv`; this is key for carrying type info during instruction selection.
  - Reusable TableGen abstractions:
    - `BinOp`, `BinOpTyped`, `TernOpTyped`, `UnOp`, `SimpleOp`.
    - `BinOpTypedGen`, `TernOpTypedGen` multiclasses generate scalar/vector and int/float/pointer variants.
  - Declares a very broad opcode surface: types (`OpType*`), constants, memory, function calls, images, arithmetic, logical, control flow, atomics, subgroup/group ops, inline asm, cooperative matrix, many Intel/KHR/EXT/ALTERA extensions.
  - Some op records carry special properties such as `isTerminator`, `isBarrier`, `isBranch`, `isReturn`, `isCodeGenOnly`.
- Dependencies: TableGen instruction infrastructure plus symbolic operand enums from `SPIRVSymbolicOperands.td`.
- Integration role: drives generated instruction info, operand decoding, asm syntax, and a portion of instruction selection. It is the declarative ABI of what the backend knows how to represent.
- Risks:
  - Huge surface area means extension opcodes can drift from spec or from the emitter/validator logic in C++.
  - Some records intentionally diverge from spec-level operand types for codegen reasons, e.g. `OpExtInst` using `i32imm` for `$set`; downstream passes must know this.
  - Pseudo/type-carrying patterns like `ASSIGN_TYPE` are central to correctness; changes here can break registry/type propagation subtly.
- Study notes: start with `ASSIGN_TYPE`, typed multiclasses, and core op families (`OpType*`, constants, memory, function, control flow). Then correlate any specific opcode with `SPIRVInstrInfo.cpp` or `SPIRVISelLowering.cpp` to see how it is validated or rewritten.
