# Research: sources/binutils-gdb/opcodes/m32r-opc.c

Source group: `group-000560-d86ebf2ba4b3`
Grouped report: `Docs/researches/groups/group-000560-d86ebf2ba4b3_research.md`

## `sources/binutils-gdb/opcodes/m32r-opc.c`
Purpose: generated opcode/syntax database plus hash-table setup for M32R instructions and macro-alias instructions.

Important symbols/configuration: `m32r_cgen_dis_hash` is the custom disassembler hash for M32R encodings. `ifmt_*` objects define instruction formats and masks. `m32r_cgen_insn_opcode_table` stores syntax plus base opcode values for real instructions. `m32r_cgen_macro_insn_table` and `m32r_cgen_macro_insn_opcode_table` do the same for aliases/macros. `m32r_cgen_init_opcode_table` binds everything into the CPU descriptor and builds regexes.

Dependencies: field table from `m32r-desc.c`, hash/regex consumers in assembler/disassembler, and `xmalloc` for macro instruction allocation.

Integration role: this file connects the abstract instruction metadata from `m32r-desc.c` to concrete syntax strings and base encodings. It is the source of truth for assembler matching and disassembler lookup buckets.

Risks: aliases and real instructions are separate tables, so syntax/encoding changes must stay synchronized. `NO-DIS` aliases are filtered from the disassembler hash, which is intentional but can affect round-trip expectations. The custom dis-hash logic is target-specific and sensitive to 16-bit vs 32-bit opcode layout.

Study notes: the macro table is where relaxable branch aliases and alternate memory syntaxes live. If you need to understand why `bc` or `ldi` has multiple assembly spellings/expansions, this is the starting point.
