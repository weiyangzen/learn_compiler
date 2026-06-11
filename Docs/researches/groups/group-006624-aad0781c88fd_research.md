## `sources/llvm-project/llvm/lib/Target/X86/X86InstrInfo.h`
- Purpose: C++ interface for X86’s `TargetInstrInfo` specialization. It exposes the backend’s instruction semantics layer used after TableGen generation: branch analysis, stack-slot detection, rematerialization, memory folding/unfolding, commuting, outlining, execution domains, machine combiner hooks, and verification.
- Important symbols:
  - Top-level helpers for condition-code mapping: `getX86ConditionCode`, `getCondFromMI`, `GetOppositeBranchCondition`, `getVPCMPImmForCond`, swapped-immediate helpers, and CCMP helpers.
  - Inline relocation/address helpers: `isGlobalStubReference`, `isGlobalRelativeToPICBase`, `isLeaMem`, `isMem`, `isAddMemInstrWithRelocation`, `isMemInstrWithGOTPCREL`.
  - `X86InstrInfo` methods show the major integration points: `analyzeBranch`, `convertToThreeAddress`, `foldMemoryOperandImpl`, `copyPhysReg`, `expandPostRAPseudo`, `reverseBranchCondition`, `getExecutionDomain`, `getMachineCombinerPatterns`, `verifyInstruction`.
  - APX/modern-X86 visible hooks: NF/non-ND opcode queries, EVEX/VEX/legacy asm comment flags, machine-combiner pattern `DPWSSD`.
- Dependencies: generated `X86GenInstrInfo.inc`, `X86RegisterInfo`, `X86InstrFMA3Info`, `X86BaseInfo`, LLVM machine IR classes (`MachineInstr`, `MachineBasicBlock`, `SelectionDAG`, `VirtRegMap`, `LiveIntervals`).
- Integration role: this header is the C++ consumer-facing contract for the `.td` instruction database. Many methods depend on operand numbering, TSFlags, register classes, and opcode families generated from TableGen.
- Risks:
  - Inline memory predicates assume fixed operand layouts (`AddrBaseReg`, `AddrScaleAmt`, etc.); any operand-shape drift in `.td` files can silently break analyses/folding.
  - Relocation helpers hardcode opcode/target-flag lists and must stay synchronized with evolving opcode variants (`_ND`, `_NF`, EVEX promotions).
  - Many methods are feature-sensitive (`NDD`, EVEX, outlining, machine combiner), so wrong opcode-family classification can cause miscompiles instead of obvious build failures.
- Study notes: read the corresponding `.cpp` for `analyzeBranch`, `foldMemoryOperandImpl`, `convertToThreeAddress`, and combiner code; those are the main consumers of the instruction metadata declared in this subset.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrInfo.td`
- Purpose: root TableGen aggregation file for X86 instruction metadata.
- Important symbols/configuration:
  - Includes are the structure here: fragments, predicates, operands, formats, utils, GISel support, then subsystem files (`Misc`, `Arithmetic`, `CMovSetCC`, `Control`, `SSE`, `AVX512`, `AVX10`, `AMX`, `RAOINT`, `System`, compiler pseudos, asm aliases).
  - This is the input that ultimately produces `X86GenInstrInfo.inc`.
- Dependencies: every included `.td` file; ordering matters because later files rely on operand classes, predicates, formats, and helper multiclasses defined earlier.
- Integration role: central assembly point for codegen, MC emission, disassembly metadata, and generated helper declarations/TSFlags.
- Risks:
  - Include ordering is semantic, not cosmetic.
  - Feature-specific files are split by subsystem, so duplicate mnemonics across legacy/VEX/EVEX/APX forms must remain globally coherent here.
- Study notes: use this file as the map of the backend’s instruction surface; for any opcode family, first locate its subsystem include here.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrKL.td`
- Purpose: defines Intel Key Locker and Wide Key Locker instructions.
- Important symbols/configuration:
  - `Encodekey` class builds `ENCODEKEY128`/`ENCODEKEY256`.
  - `Aesencdec` multiclass emits `AESENC128KL`, `AESDEC128KL`, `AESENC256KL`, `AESDEC256KL` memory forms with explicit SelectionDAG patterns returning `VR128` and `EFLAGS`.
  - `Aesencdecwide` emits wide memory-only forms (`AESENCWIDE*KL`, `AESDECWIDE*KL`).
  - Feature gates: `HasKL` and `HasWIDEKL`.
  - Fixed-register conventions are explicit: `LOADIWKEY` uses `[XMM0, EAX]`; `ENCODEKEY*` clobber multiple XMM registers plus `EFLAGS`.
- Dependencies: generic instruction templates (`I`), `opaquemem`, register classes (`VR128`, `GR32`), predicates from `X86InstrPredicates.td`, and intrinsic/pattern names such as `X86aesenc128kl` and `int_x86_loadiwkey`.
- Integration role: exposes both assembler encodings and ISel patterns for Key Locker operations, with scheduler class `WriteSystem`.
- Risks:
  - Heavy implicit `Uses`/`Defs` mean correctness depends on exact register-clobber modeling.
  - Wide forms have empty patterns and no explicit outputs, so visible support here is primarily encoding/MC metadata.
  - `opaquemem` indicates intentionally loose memory typing; downstream passes must rely on instruction semantics, not operand type precision.
- Study notes: distinguish ordinary KL (`HasKL`) from Wide KL (`HasWIDEKL`); the former has more explicit IR patterns, the latter is mostly side-effecting memory/system-style surface.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrMMX.td`
- Purpose: defines the legacy MMX instruction set plus MMX/SSE interop, load-folded variants, pseudos, and pattern lowering.
- Important symbols/configuration:
  - Reusable multiclasses dominate the file: `MMXI_binop_rm_int`, `MMXI_binop_rmi_int`, `SS3I_unop_rm_int_mm`, `SS3I_binop_rm_int_mm`, `ssse3_palign_mm`, and conversion multiclasses.
  - `MMX_SET0` is a pseudo marked rematerializable and foldable; comments say `ExpandPostRAPseudos` turns it into `pxor`.
  - Scalar/data-move surface includes `MMX_MOVD*`, `MMX_MOVQ*`, `MMX_MOVDQ2Qrr`, `MMX_MOVQ2DQrr`, and bitcast-only/codegen-only bridge ops.
  - ISA coverage spans arithmetic, shifts, comparisons, unpack/pack, shuffle, conversions, insert/extract, mask creation, and non-temporal store (`MMX_MOVNTQmr`).
  - Feature gating is layered: base `HasMMX`, then `HasSSE1`, `HasSSE2`, `HasSSSE3` depending on the opcode family.
- Dependencies: MMX-specific instruction templates/types (`MMXI`, `MMXPI`, `MMXSS38I`, `MMXSS3AI`), predicates, scheduler write classes, SDNodes like `x86mmx`, intrinsic IDs such as `int_x86_mmx_padd_b`, and load fragments like `load_mmx`.
- Integration role: provides both encoding metadata and DAG patterns mapping generic vector/MMX operations to actual MMX instructions, including folded memory forms and XMM/GPR interop.
- Risks:
  - Many ops are two-address via `Constraints = "$src1 = $dst"`, so commuting/folding/legalization behavior depends on exact register-coalescing rules.
  - Several forms are `isCodeGenOnly`/`ForceDisassemble`; they exist for MC/disassembler fidelity and should not be assumed selectable by normal codegen.
  - MMX state management is fragile by design: `MMX_EMMS`, `MASKMOVQ`, and MMX/XMM bridging rely on implicit architectural state and fixed registers (`EDI`/`RDI`).
- Study notes: follow the multiclasses first, then the concrete `defm` instantiations; most of the file is generated by those parameterized families rather than handwritten one-offs.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrMisc.td`
- Purpose: large catch-all instruction definition file for core scalar ISA, prefixes, stack/string ops, atomics, system instructions, and many post-SSE architectural extensions.
- Important symbols/configuration:
  - Core ISA surface: `NOOP*`, `ENTER`, `LEAVE*`, push/pop families, `RDFLAGS*`/`WRFLAGS*` pseudos, `POPF/PUSHF`, `POPA/PUSHA`, `BSWAP*`, `BSF/BSR`, string ops (`MOVS*`, `STOS*`, `SCAS*`, `CMPS*`, `LODS*`, `INS*`, `OUTS*`), `MOV*` register/immediate/memory families.
  - Atomic/RMW definitions: `ATOMIC_SWAP` multiclass for `XCHG*rm`, standalone `XCHG*rr`, `XADD*`, `CMPXCHG*`, `CMPXCHG8B`, `CMPXCHG16B`, and `LOCK_PREFIX`.
  - Bit-test family: `BT`, `BTC`, `BTR`, `BTS` with comments explaining why some memory+register forms are disassembly-only or avoided for performance/semantic oddities.
  - Feature blocks for many extensions: `MOVBE`, `RDRAND`, `RDSEED`, `LZCNT`, `TZCNT`, BMI/BMI2 (`BLS*`, `BEXTR`, `BZHI`, `PDEP`, `PEXT`), LWP, MWAITX, WAITPKG, MOVDIRI, MOVDIR64B, ENQCMD/S, CLZERO, HRESET, SERIALIZE, TSXLDTRK, UINTR, PREFETCHI, CMPCCXADD, CLFLUSHOPT/CLWB/CLDEMOTE, MOVRS.
  - APX/EGPR-aware duplication is visible in many `*_EVEX` and `*_NF` families.
- Dependencies: almost every infrastructure layer in this subset: operand classes, predicates, instruction-format templates, scheduler classes, SelectionDAG nodes/intrinsics, and assembler aliases.
- Integration role: this is a major portion of the generated opcode universe used by instruction selection, assembler/disassembler, scheduling, MC encoding, and post-RA transforms.
- Risks:
  - The file mixes codegen-visible ops, disassembly-only encodings, aliases, pseudos, and feature-promoted duplicates; reading it as a flat opcode list is misleading.
  - Implicit `Uses`/`Defs` are critical for system instructions and string ops; wrong modeling would break liveness or flag behavior.
  - Comments flag real semantic traps: `BT` mem+reg indexing semantics, `BSWAP16r_BAD` undefined behavior, and EVEX-promoted forms selected preferentially for RA.
- Study notes: study in blocks keyed by `let Predicates` or comments, not linearly. For any family, note whether the definition is legacy, EVEX-promoted, `_NF`, `DisassembleOnly`, or pseudo before assuming codegen behavior.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrOperands.td`
- Purpose: defines X86 operand classes, especially the nontrivial memory-addressing forms and immediate parser classes used throughout the backend.
- Important symbols/configuration:
  - Address register classes: `x86_ptr_rc`, `ptr_rc_nosp`, `ptr_rc_norex`, tailcall-specific pointer classes.
  - `X86MemOperand` is the central abstraction; its `MIOperandInfo` layout is `(base, scale, index, disp, segment)`.
  - Concrete memory operands cover normal scalar/vector widths (`i8mem`..`i512mem`, `f16mem`..`f512mem`), gather/scatter vector-memory forms (`vx32mem`, `vy64mem`, `vz32mem`), special NOREX and tailcall memory types, source/destination index operands, and absolute-offset memory operands.
  - Branch target operands model PC-relative immediates (`i8imm_brtarget`, `i32imm_brtarget`, etc.).
  - Immediate parsing types are carefully split into sign-extended and unsigned classes (`i16i8imm`, `i32i8imm`, `i64i32imm`, `u4imm`, `u8imm`, `i32u6imm`, `i64u8imm`).
  - Other notable operands: `ccode`, `AVX512RC`, `lea64mem`, and AVX-512 mask-pair register operands.
- Dependencies: register classes/HwModes, asm parser/render hooks (`addMemOperands`, `addSrcIdxOperands`, `addMemOffsOperands`, etc.), and target-specific register operands like `SEGMENT_REG`.
- Integration role: this file is the shared operand ABI for all instruction definitions in the X86 backend; the generated operand numbering is consumed directly by C++ helpers such as `isLeaMem` and memory-folding logic.
- Risks:
  - Operand layout stability matters: changing `MIOperandInfo` ordering breaks C++ code that assumes fixed indices.
  - Specialized forms (`*_NOREX`, tailcall memory classes, mode-specific offset forms) encode policy, not just syntax; using the wrong operand type can force illegal prefixes or late-pass scheduling problems.
  - Parser classes accept some intentionally broad syntactic ranges (for sign-extension); correctness relies on later semantic validation too.
- Study notes: memorize the memory tuple shapes and the distinction between normal mem operands, src/dst index operands, and absolute-offset operands; much of the backend’s special-case logic hangs off those shapes.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrPredicates.td`
- Purpose: central predicate catalog for feature gating, mode gating, code-model decisions, and per-function selection heuristics in X86 TableGen.
- Important symbols/configuration:
  - The opening comment is key: it explains the backend’s model for EGPR/APX promotion across legacy, VEX, and EVEX encoding spaces.
  - Feature predicates map almost 1:1 to `X86Subtarget` queries: `HasEGPR`, `HasNDD`, `HasKL`, `HasWIDEKL`, `HasRAOINT`, `HasSGX`, `HasMOVRS`, `HasCMPCCXADD`, and many more.
  - Mode/ABI predicates: `In64BitMode`, `Not64BitMode`, `IsX32Mode`, `IsLP64`, `In16BitMode`, `In32BitMode`, `IsWin64`, `NotWin64`.
  - Per-function recomputed predicates: `OptForSize`, `OptForMinSize`, `UseIncDec`, calling-convention checks, import-call optimization flags.
  - Hardware modes at the end (`X86_32`, `X86_64`, `X86_64_X32`) feed register/operand definitions.
- Dependencies: `X86Subtarget`, `MachineFunction`, `TargetMachine`, assembler predicate support, and frame-lowering/calling-convention helpers.
- Integration role: every feature-duplicated instruction family in this subset depends on these predicates for legal selection and for assembler acceptance.
- Risks:
  - Some predicates encode policy preference, not mere availability (`HasEGPR` vs promoted legacy forms, `PreferLegacySetCC`, `UseIncDec`), so misuse can change code quality or legality.
  - `RecomputePerFunction = 1` predicates depend on `MF`; using them where only subtarget-global behavior is intended would be incorrect.
- Study notes: when reading duplicate instruction defs in other files, check here first to understand why both forms exist and which one should win.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrRAOINT.td`
- Purpose: defines Intel RAO-INT memory arithmetic instructions.
- Important symbols/configuration:
  - Custom SelectionDAG nodes: `X86rao_add`, `X86rao_or`, `X86rao_xor`, `X86rao_and`, all chain-carrying, may-store, and memory-operating.
  - `RaoInt` multiclass emits `AADD`, `AAND`, `AOR`, `AXOR` in 32-bit and 64-bit memory-destination forms.
  - Encoding split is explicit: legacy/T8 for `NoEGPR`, EVEX/T_MAP4 for `HasEGPR` in 64-bit mode.
- Dependencies: `X86ISD::*` custom nodes, generic `BinOpMR_M` templates, predicates `HasRAOINT`/`HasEGPR`, and integer type descriptors `Xi32`/`Xi64`.
- Integration role: this is a SelectionDAG lowering surface for RAO-INT operations that mutate memory directly, not a generic arithmetic family.
- Risks:
  - Only memory forms are defined here, so consumers must already be in the custom lowering path.
  - Semantics rely on custom SDNodes plus implicit instruction-template behavior; there is little redundancy in the metadata.
- Study notes: compare with the atomic RMW families in `X86InstrMisc.td`; RAO-INT is modeled as its own DAG operation family rather than piggybacking on generic atomics.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrSGX.td`
- Purpose: minimal definition file for Intel SGX instructions.
- Important symbols/configuration:
  - Defines `ENCLS`, `ENCLU`, and `ENCLV`.
  - All are gated by `HasSGX`, use `WriteSystem`, and share `0F 01` encodings with different ModRM selectors.
- Dependencies: generic `I` instruction template, `TB` map/prefix encoding, predicate infrastructure.
- Integration role: provides encoding/scheduling metadata for assembler, disassembler, and any codegen path that references SGX opcodes.
- Risks:
  - No explicit patterns, implicit register contracts, or aliases are shown here, so semantics are mostly outside this file.
  - Because these are system instructions, side-effect modeling elsewhere is important even though the visible defs are sparse.
- Study notes: this file is intentionally thin; if behavior questions arise, the next place to look is intrinsic/lowering code rather than more TableGen structure here.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrSNP.td`
- Purpose: defines AMD Secure Nested Paging instructions and their aliases.
- Important symbols/configuration:
  - Instructions: `PSMASH`, `PVALIDATE64`, `PVALIDATE32`, `RMPUPDATE`, `RMPADJUST`, `RMPQUERY`.
  - All use `WriteSystem`; unlike SGX, these defs heavily encode implicit register protocols with `Uses`/`Defs` on `RAX/EAX`, `RCX/ECX`, `RDX/EDX`, and `EFLAGS`.
  - Mode split is explicit for `PVALIDATE64` vs `PVALIDATE32`.
  - `InstAlias` entries expose user-facing operandless spellings that document the architectural fixed-register calling convention.
- Dependencies: predicate/mode infrastructure (`In64BitMode`, `Not64BitMode`), generic instruction template, TB plus `XS`/`XD` prefixes.
- Integration role: MC/assembler/disassembler surface for SNP operations, with enough implicit register metadata for machine-level correctness.
- Risks:
  - The visible instructions have no explicit operands, so the implicit `Uses`/`Defs` are the entire contract; mistakes there would be severe.
  - Aliases can hide the fixed-register nature unless the reader notices the attached register spellings.
- Study notes: this file is a good example of X86 system instructions whose “real operands” are architectural registers rather than explicit machine operands.
