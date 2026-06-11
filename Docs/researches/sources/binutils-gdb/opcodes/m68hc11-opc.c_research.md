# Research: sources/binutils-gdb/opcodes/m68hc11-opc.c

Source group: `group-000561-5c237786a3a4`
Grouped report: `Docs/researches/groups/group-000561-5c237786a3a4_research.md`

## `sources/binutils-gdb/opcodes/m68hc11-opc.c`

Purpose: this file is the opcode database for Motorola 68HC11/68HC12/9S12X and XGATE in GNU opcodes. Its main output is `m68hc11_opcodes[]`, a large static table of `struct m68hc11_opcode` entries describing mnemonic, operand form, encoded opcode/page bits, instruction size, min/max cycles, CCR flag effects, CPU applicability, and XGATE mask; `m68hc11_num_opcodes` is derived from `TABLE_SIZE`.

Important symbols/configuration:
- CCR-composition macros like `M6811_NZVC_BIT`, plus flag-effect shorthands such as `CHG_NZVC`, `CLR_V_CHG_NZ`, `SET_Z_CLR_NVC`; these compress repetitive status-flag metadata into tuple initializers.
- Operand-format aliases map local names like `OP_IMM8`, `OP_IDX_2`, `OP_JUMP_REL16`, `OP_EXG_MARKER` onto constants from `opcode/m68hc11.h`, making the table readable while preserving encoded mode bits.
- The leading block comment documents field ordering for each initializer, which is critical because the table is positional, not designated.
- `m68hc12_alias[]` is a second compatibility table translating legacy 68HC11 mnemonics into 68HC12 source-level expansions, with `m68hc12_num_alias` as its count.

Dependencies/integration role:
- Depends on `opcode/m68hc11.h` for CPU bitmasks, operand encoding constants, CCR bit constants, and structure definitions.
- This file is pure data for assembler/disassembler logic elsewhere in binutils-gdb; consumers can match mnemonics, validate addressing modes, emit opcodes, report cycle counts, and expose aliases without hardcoding ISA rules.
- XGATE support is integrated into the same table, including different operand encodings (`M68XG_OP_*`) and masks used to prevent incorrect disassembly of pseudo forms.

Risks:
- The table is heavily manual and repetitive; duplicated mnemonics across CPUs/addressing modes make copy/paste errors easy.
- The file header explicitly notes S12X min/max cycles are not updated, so timing metadata is known incomplete.
- Several S12X `movb`/`movw` variants are commented out with a note that enabling them “causes a problem”, signaling known coverage gaps or decoder conflicts.
- Some entries use synonyms or alias-like duplicates (`asl`/`lsl`, `bcc`/`bhs`, XGATE pseudo 16-bit immediates), so downstream matching order matters.

Study notes:
- Read this as declarative ISA specification, not algorithmic code.
- The most useful anchors are the operand macros, CPU masks, and flag-effect macros; once understood, the giant table is mostly pattern expansion.
- Pay attention to page-prefix handling (`OP_PAGE2/3/4`) and CPU-specific opcode reuse, since identical mnemonics often map to different encodings by architecture.
