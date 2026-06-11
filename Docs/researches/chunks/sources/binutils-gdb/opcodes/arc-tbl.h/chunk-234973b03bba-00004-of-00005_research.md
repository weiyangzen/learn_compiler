## `sources/binutils-gdb/opcodes/arc-tbl.h`

This chunk is a dense slice of the ARC opcode-definition table: each row maps a mnemonic plus operand form to a fixed opcode word, mask, ISA availability flags, functional class/subclass, operand descriptors, and suffix/constraint flags. The visible region covers a large middle section of the ISA, especially multiply/DSP forms (`msub*`, `mul*`, `qmach*`, `qmpyh*`, vector ops), arithmetic/logical core ops (`neg`, `or`, `rsub`, `sub*`, `subs*`, `sbc*`), comparison/set-condition families (`rcmp`, `tst`, `seteq/setge/setgt/seths/setle/setlo/setlt/setne`, generic `setcc`), control/kernel instructions (`nexttask`, `seti`, `sflag`, `sleep`, `sync`, `swi`, `rtie`), AUX-register store `sr`, and memory-store encodings (`st`, `std`, short `st*_s` forms).

Important visible symbols/patterns:
- ISA gating is encoded in flags like `ARC_OPCODE_ARC600`, `ARC_OPCODE_ARC700`, `ARC_OPCODE_ARCv2EM`, `ARC_OPCODE_ARCv2HS`.
- Functional grouping uses categories/subfeatures such as `DSP`, `MPY`, `DIVREM`, `LOGICAL`, `ARITH`, `STORE`, `CONTROL`, `KERNEL`, `AUXREG`, `SCOND`, with secondary tags like `DIV`, `MPY9E`, `CD1`, `SHFT1`, `SHFT2`, `LL64`.
- Operand descriptors are table-driven: `RA`, `RB`, `RC`, `ZA`, `LIMM`, `LIMMdup`, `RBdup`, `RB_CHK`, `RA_CHK`, `UIMM6_20`, `SIMM12_20`, short-form operands like `RB_S`, `RC_S`, `ZA_S`, addressing markers like `BRAKET`/`BRAKETdup`, and width-specific immediates (`UIMM7_A32_11_S`, `SIMM9_8`, `W6`, `RCD`).
- Suffix/constraint flags encode optional syntax/features such as `C_F`, `C_CC`, `C_DI16`, `C_AA27`, `C_ZZ29`, `C_ZZ_D`, `C_ZZ_B`, `C_ZZ_H`, `C_NE`, `C_CC_NE`.

Dependencies/integration role:
- This header is clearly consumed by ARC assembler/disassembler logic as declarative instruction metadata rather than executable logic.
- The operand/suffix enums and ISA feature constants must match shared definitions elsewhere in the opcode subsystem; this table is only meaningful in combination with those decoders/printers.
- Integration depends heavily on row order and mask specificity because many encodings overlap by ISA, alias, or operand spelling.

Risks visible in this chunk:
- There are many duplicate or near-duplicate encodings with different semantic groupings or operand spellings, for example `mul64`, `rem`/`remu`, `negsh` vs `negsw`, `normh` vs `normw`, `sexh` vs `sexw`, and generic `setcc` overlapping specialized `seteq`/`setlt`-style rows. Any reorder can change canonical disassembly or parsing precedence.
- Some encodings differ only by architecture gate or a single flag bit; mistakes here would silently expose instructions on the wrong ARC variant.
- Short-form and zero-register aliases (`ZA`, `ZA_S`) are represented as separate rows, so maintenance must preserve both compact syntax and full syntax behavior.
- Store/AUX-register forms combine addressing decorators (`.di`, `.aa`, `<zz>`) with immediate shape changes, making mask errors especially dangerous for ABI-relevant code generation/disassembly.

Study notes:
- Read this file as a data DSL: mnemonic + opcode/mask + ISA mask + operand schema.
- The chunk shows systematic generation patterns: for most mnemonics there are families for register, `u6`, `s12`, `limm`, conditional-code, and zero-destination forms.
- The `set*`/`setcc` area is a good example of specialization layered over a generic comparator encoding space.
- The `st`/`std` rows are the most ABI-sensitive part here because they encode address mode, width, and short/long instruction variants in one place.
