# Research: sources/binutils-gdb/opcodes/fr30-opc.c

Source group: `group-000544-6fa8ac7e5112`
Grouped report: `Docs/researches/groups/group-000544-6fa8ac7e5112_research.md`

## `sources/binutils-gdb/opcodes/fr30-opc.c`
- Purpose: generated FR30 opcode metadata table. It defines instruction formats, the concrete opcode table, alias macro-insns, hash policies, and CPU descriptor initialization.
- Important symbols/config: `CGEN_IFMT ifmt_*` format descriptors, `fr30_cgen_insn_opcode_table`, `fr30_cgen_macro_insn_table`, `fr30_cgen_macro_insn_opcode_table`, `asm_hash_insn_p`, `dis_hash_insn_p`, and `fr30_cgen_init_opcode_table`.
- Key structure: each `ifmt_*` records base length, full length, base mask, and participating fields; each opcode entry pairs syntax with a base opcode value. The main table enumerates the full FR30 ISA, including variable-length immediates (`ldi:20`, `ldi:32`), delayed branches/calls, register-list ops, and coprocessor ops.
- Dependencies: relies on `fr30-desc.h`/`fr30-opc.h`, CGEN core types, `xmalloc`, and a separately provided `fr30_cgen_build_insn_regex` routine for assembler-side matching.
- Integration role: this is the canonical instruction inventory used by both assembly and disassembly. `fr30_cgen_init_opcode_table` plugs opcode entries, macro aliases, field sizing, and hash callbacks into `CGEN_CPU_DESC`.
- Risks: the disassembly hash is intentionally shallow and collision-heavy, so correctness depends on later base-mask validation. Macro-insns are marked `NO_DIS|ALIAS`; if those flags are wrong, the assembler/disassembler view of the ISA diverges. Runtime allocation of macro `CGEN_INSN` entries is one-way initialization with no visible teardown.
- Study notes: use `ifmt_*` plus the operand switches in `fr30-ibld.c` together. This file answers “which operands appear where,” while `fr30-ibld.c` answers “how those operands are encoded.”
