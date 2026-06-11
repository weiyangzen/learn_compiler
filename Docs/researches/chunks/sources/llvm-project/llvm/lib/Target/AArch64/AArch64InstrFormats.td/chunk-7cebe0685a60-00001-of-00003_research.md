## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrFormats.td` (partial chunk)

Purpose: this chunk is the AArch64 backend’s core TableGen “format library.” It defines reusable instruction/operand classes, pattern fragments, immediate encoders, alias helpers, and large families of instruction templates that later `.td` files instantiate into concrete AArch64, SVE/SME, FP, system, load/store, and AdvSIMD instructions.

Important symbols/configuration:
- `AArch64Inst`, `Pseudo`, `EncodedI`, `I`: base instruction hierarchy. `AArch64Inst` carries the 32-bit `Inst` encoding, `Unpredictable`/`SoftFail`, namespace, `Format`, and packed `TSFlags` for SVE/SME-specific metadata (`DestructiveInstType`, `FalseLanes`, `SMEMatrixType`, `ElementSize`, `isWhile`, `isPTestLike`).
- Operand/parser building blocks: many `AsmOperandClass` and `Operand` defs encode parser, printer, decoder, and predicate behavior for labels, immediates, shifts, extends, logical immediates, vector indexes, barrier/system operands, and memory addressing modes. Examples: `LogicalImm32Operand`, `AddSubImmOperand`, `UImmScaledMemoryIndexed`, `MemXExtend64Operand`.
- Selection/pattern helpers: `ComplexPattern`, `PatFrag`, `SDNodeXForm`, and GI equivalents (`GIComplexOperandMatcher`, `GISDNodeXFormEquiv`, `GICustomOperandRenderer`) bridge SelectionDAG and GlobalISel. Examples: `extract_high_*`, `am_indexed*`, `ro_*indexed*`, `logical_imm*_XFORM`, `fpimm*XForm`.
- Major instruction template families visible here:
  - system/control flow: `BaseSystemI`, `MRSI`, `MSRI`, `BranchCond`, `CmpBranch`, `TestBranch`, `BImm`
  - integer ALU: `AddSub`, `AddSubS`, `LogicalImm`, `LogicalReg`, `BitfieldImm`, `ExtractImm`, `Div`, `Shift`, `MulAccum`
  - address generation / memory: `ADRI`, `LoadUI`, `StoreUI`, `LoadUnscaled`, `Load/Store{Pre,Post}Idx`, pair/exclusive/acquire/release/memtag families
  - FP/scalar SIMD: `FPToInteger*`, `IntegerToFP*`, `FPConversion`, `FPMoveImmediate`, `FPComparison`, `FPCondSelect`
  - AdvSIMD vector families: `BaseSIMDThreeSameVector`, `BaseSIMDTwoSameVector`, plus many multiclasses for integer/FP/vector-long/dot/FP8 forms.

Dependencies and integration role:
- Relies heavily on LLVM TableGen primitives (`Instruction`, `Operand`, `RegisterOperand`, `PatFrag`, `ComplexPattern`, `InstAlias`, `ImmLeaf`, `TImmLeaf`, `SDNodeXForm`).
- Encapsulation assumes backend C++ support functions exist with matching names, e.g. `SelectAddrModeIndexed64`, `getAdrLabelOpValue`, `DecodeAddSubImmShift`, `AArch64_AM::encodeLogicalImmediate`, `AArch64BTIHint::lookupBTIByEncoding`.
- Connects parser/disassembler/MC encoding with instruction selection and scheduling in one place: classes simultaneously define asm syntax, binary bit layout, predicates, decoder hooks, aliases, SelectionDAG patterns, GlobalISel equivalents, and sched classes like `WriteLD`, `WriteI`, `WriteFCvt`.
- This is infrastructure, not final opcode inventory: later AArch64 `.td` files instantiate these templates with concrete opcodes and predicates.

Risks / sharp edges:
- Encoding ambiguity is actively managed but fragile: many classes depend on exact bit placement, reserved-bit handling, or post-encode fixups (`fixMulHigh`, `fixLoadStoreExclusive`, `fixOneOperandFPComparison`).
- Alias/decoder overlap is common and explicitly noted, e.g. `MSRpstate*` vs `MSRI`, `PRFM` vs `RPRFM`, `hint` aliases like `BTI`/`PSB`; incorrect decoder ordering can change disassembly behavior.
- `Unpredictable`/`SoftFail` fields matter for architecturally reserved encodings; missing them would silently accept bad encodings.
- Selection is duplicated across SDAG and GISel; adding a new operand or transform usually needs both classic and `gi_*` definitions to stay consistent.
- Several immediate forms encode scaled or transformed values (`UImmS*XForm`, `SImmS*XForm`, logical immediate encoding). Bugs here would manifest as correct syntax but wrong machine code.

Study notes:
- Read top-down: base instruction metadata -> operand classes -> addressing modes -> instruction families. The file is designed as a toolkit.
- Multiclasses are the key abstraction: understand one family like `AddSub` or `LoadUI`, then map how width, register class, predicates, and aliases expand into many instructions.
- Track three planes at once for each definition: asm/parser behavior, binary encoding fields, and selection pattern(s).
- The visible chunk already spans generic A64, system instructions, FP, exclusive memory, MTE, and early AdvSIMD; later chunks likely continue the same pattern with more specialized vector/SVE/SME forms.
