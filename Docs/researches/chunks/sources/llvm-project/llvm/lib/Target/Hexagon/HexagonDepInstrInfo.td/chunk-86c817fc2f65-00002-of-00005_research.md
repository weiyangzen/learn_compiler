## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepInstrInfo.td`

This chunk is a TableGen instruction-definition slice for the LLVM Hexagon backend. It defines many concrete `HInst` records for Hexagon load/store, return, multiply/DSP, shift/bitfield, and predicated memory operations. These records feed LLVM’s generated instruction descriptors, assembler/disassembler encodings, scheduling/type metadata, predicate handling, and codegen selection/mapping.

Important visible instruction families include:

- `L2_pload*`: predicated loads for byte/half/word/doubleword, signed and unsigned forms, base+immediate and post-increment forms, plus `_zomap` zero-offset mapping pseudos.
- `L4_load*`, `L4_pload*`: extended/absolute/base-register/base-long-offset loads, predicated variants, FIFO/aligned loads, locked/acquire loads, and raw dealloc-return forms.
- `L4_*_memop*`: memory read-modify-write operations such as `+=`, `-=`, `&=`, `|=`, plus immediate bit set/clear variants.
- `L6_memcpy`, `L6_return_map_to_raw`, `L6_deallocframe_map_to_raw`: architecture-gated special operations and mapping pseudos.
- `M2`, `M4`, `M5`, `M6`, `M7`: multiply, multiply-accumulate, complex multiply, vector multiply, DSP/audio, polynomial multiply, and logical compound operations.
- `PS_*abs`: absolute load/store pseudos or packet-style absolute memory forms, with must-extend decoder namespace and predicability.
- `S2_*`: shifts, bit operations, bitfield insert/extract, frame allocation, CABAC, and predicated stores.

Key metadata patterns:

- Encoding is set by `Enc_*` classes and explicit `Inst{bit-range}` assignments.
- Register classes include `IntRegs`, `DoubleRegs`, `PredRegs`, and `ModRegs`.
- Memory metadata uses `addrMode`, `accessSize`, `mayLoad`, `mayStore`, `isNVStore`, `isNVStorable`, `isNewValue`, and `opNewValue`.
- Predicate metadata uses `isPredicated`, `isPredicatedFalse`, `isPredicatedNew`, `isPredicable`, and predicate register operands such as `$Pt4`/`$Pv4`.
- Immediate extension metadata uses `isExtendable`, `isExtended`, `opExtendable`, `isExtentSigned`, `opExtentBits`, `opExtentAlign`, and sometimes `DecoderNamespace = "MustExtend"`.
- Feature gates use `Requires<[HasV62]>`, `HasV65`, `HasV66`, `HasV67`, `HasV68`, `UseAudio`, `UseCabac`, and `UseCompound`.
- Accumulator-style instructions enforce tied operands via `Constraints = "$Rx32 = $Rx32in"` or double-register equivalents.
- Saturating arithmetic records usually define `Defs = [USR_OVF]`.
- Return/frame instructions define ABI-relevant effects: `Uses = [FRAMEKEY]`, `Defs = [PC, R29]`, `isReturn`, `isTerminator`, `isIndirectBranch`, `isBarrier`, and `isTaken`.

Dependencies are TableGen-side backend abstractions not visible here: `HInst`, instruction type classes such as `TypeLD`, `TypeST`, `TypeM`, `TypeS_2op`, `TypeS_3op`, register classes, operand immediate classes like `u32_0Imm`, `u29_3Imm`, `s4_0Imm`, encoding classes like `Enc_323f2d`, and Hexagon-specific predicates/features. This chunk assumes those definitions exist elsewhere.

Integration role: these records are the declarative source for generated Hexagon instruction tables. The assembler syntax strings define accepted/printed mnemonics, the bit assignments define binary encodings, and semantic flags drive instruction selection, predication, packet constraints, scheduling, hazard handling, memory behavior, and disassembly. The `_zomap`, `_map_to_raw`, and other pseudo records provide codegen-only lowering aliases without final machine encodings.

Risks and gotchas:

- Many instructions differ only by a few bits or flags; copy/paste mistakes in `Inst{}` ranges, predicate flags, or signedness/alignment metadata would silently produce wrong assembly or decoding.
- `opExtendable` indices must match operand ordering; several records use different indices for absolute, base+offset, and long-offset forms.
- `opNewValue` varies by instruction shape, especially new-value stores; wrong indices can corrupt dependency modeling.
- `hasNewValue`/`isNewValue`/`isNVStore`/`isNVStorable` are easy to confuse and affect packet legality and forwarding.
- Feature-gated records must align with architectural availability; missing or excessive `Requires` gates can expose illegal instructions or hide valid ones.
- Return and frame instructions carry ABI-sensitive register effects; incorrect `Uses`/`Defs`/terminator/barrier flags can break control-flow and prologue/epilogue codegen.
- Pseudos marked `isCodeGenOnly` or `isPseudo` should not be treated as encodable instructions unless later lowered/mapped.

Study notes: read this file as a generated-looking but semantically dense instruction inventory. Track each family by suffix: `t/f` means predicate true/false, `new` uses `.new` predicate, `_io` is base+immediate offset, `_pi` is post-increment, `_rr` is base+register offset, `_ur` is shifted-register plus long immediate, `_abs/_ap` are absolute/absolute-set forms, and `_zomap` maps zero-offset syntax. For arithmetic/DSP records, watch `prefersSlot3`, tied accumulator constraints, and `USR_OVF` side effects. For memory records, the most important fields are address mode, access size, extension metadata, predicate metadata, and load/store side effects.
