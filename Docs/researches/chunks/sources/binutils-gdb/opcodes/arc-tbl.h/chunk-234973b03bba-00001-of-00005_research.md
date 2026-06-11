## `sources/binutils-gdb/opcodes/arc-tbl.h`

This chunk is a generated-looking opcode definition table for ARC in `libopcodes`. Each entry pairs a mnemonic with a fixed opcode value, mask, ISA availability flags, an instruction class/subclass, operand descriptors, and optional suffix/condition metadata. The leading comments show the human-readable form plus bit layout, and the initializer immediately below encodes the same rule in machine-readable form.

Important visible symbols:
- ISA gating: `ARC_OPCODE_ARC600`, `ARC_OPCODE_ARC700`, `ARC_OPCODE_ARCv2EM`, `ARC_OPCODE_ARCv2HS`
- semantic buckets: `ARITH`, `LOGICAL`, `DSP`, `BRANCH`, `BRCC`, `AUXREG`, `BITSTREAM`, `FLOAT`, `DIVREM`, `KERNEL`, `CONTROL`
- subcategories/feature tags: `NONE`, `SHFT1`, `SHFT2`, `COND`, `DIV`, `DPX`, `DPA`, `CD1`, `CD2`
- operand descriptors: `RA`, `RB`, `RC`, `ZA`, `LIMM`, `LIMMdup`, `UIMM6_20`, `SIMM12_20`, compressed-register forms like `RB_S`, `RC_S`, plus checked forms like `RA_CHK`, `RB_CHK`
- suffix/qualifier descriptors: `C_F`, `C_CC`, `C_D`, `C_T`, and specific branch conditions like `C_CC_EQ`, `C_CC_NE`, `C_CC_LT`

Dependencies and integration role:
- This header clearly depends on struct/enum/macro definitions elsewhere for opcode records, operand kinds, ISA flags, and condition/suffix bits.
- It is central to assembler/disassembler behavior: the table gives matching masks for decode, operand layout for pretty-printing/parse, and ISA constraints for accepting/rejecting instructions.
- The chunk covers multiple encoding families: normal 32-bit ALU ops, compressed `_s` forms, branch/branch-on-compare forms, DSP/bitstream ops, auxiliary register instructions, and floating/DSP hybrid instructions.

Risks and maintenance concerns visible from the chunk:
- Ordering likely matters. There are many overlapping encodings distinguished only by ISA flags, category tags, or slightly tighter masks; a consumer that matches in the wrong order could decode to the wrong mnemonic.
- Duplicate bit patterns are common and appear intentional. Examples include `abssh` vs `abssw`, and repeated `div` entries under both `DIVREM` and `DSP`. That makes table consumers sensitive to architecture filtering and semantic tie-break rules.
- The table is highly hand-maintenance-hostile: every row repeats hex opcode, mask, operand schema, and a binary-pattern comment. Any mismatch between comment and initializer would be hard to spot.
- Special operands like `ZA`, `LIMMdup`, bracket pseudo-operands, and `_CHK` variants imply nontrivial validation rules outside this file.

Study notes:
- Read each row as: mnemonic -> opcode/mask -> ISA scope -> semantic class -> operands -> suffixes.
- The comments are the best entry point: they expose register/immediate fields (`bbb`, `CCCCCC`, `uuuuuu`, `ssssss`) and show when an instruction has optional flag-setting, condition-code, delay-slot, or `.T` forms.
- Patterns repeat systematically across mnemonics: base register-register form, zero-destination form, conditional form, `u6`, `s12`, `limm`, and compressed `_s` variants. Learning one family like `add`/`adc`/`and` makes the rest easier to scan.
- This chunk is only a partial file view; it covers the beginning of the table from `abs` through a truncated `divf` family.
