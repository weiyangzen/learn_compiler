# Research: sources/binutils-gdb/gas/config/m68k-parse.h

Source group: `group-000173-8cda1cea4886`
Grouped report: `Docs/researches/groups/group-000173-8cda1cea4886_research.md`

## `sources/binutils-gdb/gas/config/m68k-parse.h`
- Purpose: shared ABI between the m68k parser (`m68k.y`) and assembler backend (`tc-m68k.c`) for registers, operand forms, sizes, PIC relocation tags, and parsed operand structures.
- Important symbols/configuration: large `enum m68k_register` with ordering constraints called out in comments; `enum m68k_size`; `struct m68k_indexreg`, `struct m68k_exp`, `struct m68k_op`; parser entrypoint `m68k_ip_op`; global `flag_reg_prefix_optional`.
- Dependencies: uses GAS core types like `expressionS`; `OBJ_ELF` gates PIC relocation support via `enum pic_relocation`.
- Integration role: effectively defines the parser/backend contract for operand decoding, including special register classes, register lists, displacement expressions, and MAC/EMAC-specific syntax.
- Risks/study notes: several comments document required enum contiguity/grouping for downstream instruction encoding logic (`DATA/ADDR`, movec register block, half-register ordering). These are latent ABI constraints: reordering entries can silently break assembler semantics.
