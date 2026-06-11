# Research: sources/binutils-gdb/opcodes/alpha-opc.c

Source group: `group-000536-faa9691368ea`
Grouped report: `Docs/researches/groups/group-000536-faa9691368ea_research.md`

## `sources/binutils-gdb/opcodes/alpha-opc.c`
- Purpose: canonical Alpha opcode/operand database for assembler/disassembler use in libopcodes.
- Important symbols: helper insert/extract functions such as `insert_rba`/`extract_rba`, `insert_za`/`extract_za`, `insert_bdisp`/`extract_bdisp`, `insert_jhint`/`extract_jhint`, `insert_ev6hwjhint`/`extract_ev6hwjhint`; operand table `alpha_operands[]`; opcode table `alpha_opcodes[]`; exported counts `alpha_num_operands` and `alpha_num_opcodes`.
- Configuration/modeling: operand entries encode `bits`, `shift`, relocation id, operand flags, and optional insert/extract hooks. Macro families (`OPR`, `MEM`, `FP`, `BRA`, `SPCD`, `EV*HWMEM`, etc.) normalize Alpha encoding formats. ISA gating uses flags like `BASE`, `EV4`, `EV5`, `EV6`, `BWX`, `CIX`, `MAX`.
- Dependencies: `opcode/alpha.h` for structure layouts, flags, and relocation constants; `bfd.h` and `opintl.h` for reloc ids and translated diagnostics.
- Integration role: shared source of truth for Alpha instruction decoding/encoding. `alpha-dis.c` depends on its ordering and operand semantics; assemblers would use the same metadata for insertion and validation.
- Risks: table ordering is correctness-sensitive because the disassembler takes the first matching row; aliases/pseudos intentionally shadow more general instructions. The file is large and duplication-heavy, especially EV4/EV5/EV6 hardware load/store variants, making maintenance error-prone. There are visible uncertainty comments like `/* ??? 8 */` and `/* ??? 9 */` on some EV6 store encodings.
- Study notes: read the operand table before the opcode table; many “odd” mnemonics are explained by fake operands and pseudo entries. The comments explicitly distinguish aliases, pseudo-ops, and extra stylized forms, which matters when interpreting why multiple rows share the same encoding.
