## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrFormats.td`

Partial TableGen view defining many reusable AArch64 instruction-format classes and multiclasses, mostly for AdvSIMD/NEON plus later architecture extensions. It encodes instruction bit layouts, operands, asm syntax, scheduling classes, predicates, aliases, and SelectionDAG patterns.

Purpose:
- Provides format templates for AArch64 SIMD vector/scalar instructions, indexed-element forms, shifts, loads/stores, crypto, atomics, MOPS, CSSC, LRCPC3, ITE, THE/RCW, LSE128, SYSINSTR128, CPA, and compare-branch encodings.
- Bridges LLVM IR/SelectionDAG nodes and target intrinsics to concrete AArch64 machine instructions via `Pat`, `Intrinsic`, `SDPatternOperator`, and `InstAlias`.

Important symbols and patterns:
- SIMD base classes: `BaseSIMDMixedTwoVector`, `BaseSIMDCmpTwoVector`, `BaseSIMDFPCvtTwoVector`, `BaseSIMDDifferentThreeVector`, `BaseSIMDThreeScalar`, `BaseSIMDTwoScalar`, `BaseSIMDIndexed`, `BaseSIMDVectorShift`.
- Tied-output variants use constraints like `"$Rd = $dst"` for destructive/accumulating forms.
- Predicate gating is pervasive: `HasNEON`, `HasFullFP16`, `HasAES`, `HasRDM`, `HasComplxNum`, `HasLSE`, `HasLSFE`, `HasLSUI`, `HasTHE`, `HasD128`, `HasV8_7a`, `HasITE`, and streaming-safety predicates.
- FP operations usually set `mayRaiseFPException = 1` and `Uses = [FPCR]`; FP8-related forms additionally use `FPMR` and sometimes `mayLoad = 1`.
- Many high-half or “2” SIMD forms are emitted through explicit `Pat` rules using `concat_vectors`, `INSERT_SUBREG`, `IMPLICIT_DEF`, and `extract_high_*`.
- Indexed lane forms manually map index bits into instruction fields, commonly `Inst{21}`, `Inst{20}`, and `Inst{11}`.
- Load/store multiclasses generate no-index and post-index AdvSIMD forms plus aliases for layout-qualified syntax and immediate post-index forms via `XZR`.

Dependencies:
- Relies on TableGen base classes and operands defined elsewhere: `I`, `Sched`, register classes/operands such as `V64`, `V128`, `FPR32`, `GPR64sp`, vector-list operands, index operands, immediate operands, and scheduling resources like `WriteVq`, `WriteVd`, `WriteAtomic`.
- Depends on AArch64-specific DAG nodes/intrinsics such as `AArch64duplane*`, `AArch64dup`, `AArch64ext`, `int_aarch64_neon_*`, atomic PatFrags, and crypto/FP intrinsic nodes.
- Decoder and parser hooks are named but not defined here, for example `DecodeModImmInstruction`, `DecodeCPYMemOpInstruction`, `DecodeSETMemOpInstruction`, and complex-rotation parser/printer methods.

Integration role:
- This file is infrastructure for generated assembler, disassembler, instruction selector, and MC layer behavior.
- Instruction definitions elsewhere can instantiate these multiclasses to avoid repeating encodings for each mnemonic.
- The alias definitions normalize accepted assembly spellings into canonical instruction records.
- Pattern definitions determine when LLVM codegen selects specialized AArch64 instructions for vector math, atomics, loads/stores, crypto, and newer architectural features.

Risks:
- Bitfield mistakes are high impact: a wrong `Inst{}` assignment silently creates incorrect encodings or decoder conflicts.
- Predicate mistakes can expose unsupported instructions or hide legal ones, especially for FP16, SME streaming-safe forms, crypto, LSE/THE, and newer Armv9 features.
- Tied operand constraints must match actual instruction semantics; wrong constraints can corrupt register allocation or produce invalid destructive forms.
- Alias priority values and near-duplicate asm strings can affect assembler parsing unexpectedly.
- Selection patterns using `bitconvert`, `extract_high_*`, `SUBREG_TO_REG`, or transformed immediates are fragile because type or lane mismatches may select wrong instructions.
- Several classes use empty scheduling `Sched<[]>` or FIXME comments, indicating incomplete scheduling modeling for newer operations.

Study notes:
- Read this as a library of instruction templates, not final mnemonic definitions.
- For any concrete instruction, trace from its `defm` instantiation to the relevant base class to understand encoding, predicates, asm syntax, and DAG selection.
- Pay special attention to `Q`, `U`, `size`, `opc`, and lane-index bit plumbing; these fields are the core of most encodings here.
- For loads/stores and atomics, verify `mayLoad`, `mayStore`, `hasSideEffects`, writeback constraints, and alias forms together.
