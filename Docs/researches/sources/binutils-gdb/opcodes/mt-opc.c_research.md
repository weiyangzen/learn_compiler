# Research: sources/binutils-gdb/opcodes/mt-opc.c

Source group: `group-000569-9c68bb00af3b`
Grouped report: `Docs/researches/groups/group-000569-9c68bb00af3b_research.md`

## `sources/binutils-gdb/opcodes/mt-opc.c`
- Purpose: generated opcode/syntax database plus hash-table initialization for MT. It ties instruction numbers to syntax strings, encoding formats, base opcode values, and assembler/disassembler hash policies.
- Important symbols/configuration: `mt_cgen_insn_supported`, `mt_asm_hash`, many `ifmt_*` format descriptors, `mt_cgen_insn_opcode_table`, empty macro tables, and `mt_cgen_init_opcode_table`. `CGEN_VALIDATE_INSN_SUPPORTED` is honored via `mt_cgen_insn_supported`.
- Instruction format model: `CGEN_IFMT` entries define size, mask, and participating ifields for each encoding family (`ifmt_add`, `ifmt_brlt`, `ifmt_fbcb`, `ifmt_loop`, etc.). Opcode table entries then pair syntax with a format and a base constant such as `0x31000000` for `brlt`.
- Hashing/integration: assembler hashing uses custom `mt_asm_hash`, which scans mnemonic text until whitespace and lowercases characters. Disassembler hashing is overridden to use high opcode bits through `CGEN_DIS_HASH`, reducing collisions caused by variable low bits. `mt_cgen_init_opcode_table` attaches opcode records to the `CGEN_INSN` array allocated in `mt-desc.c` and builds regexes per insn.
- Coverage notes: the table includes both generic ALU/control instructions and MT-specific multi-field operations; several instructions share the same `ifmt_*` and differ only by base opcode. Macro-insn tables are empty, so there are no generated aliases/expansions here.
- Risks/study notes: base opcode uniqueness is not enough by itself; correctness depends on the `ifmt_*` masks excluding operand bits precisely. Some mnemonics in comments differ from stored public names, e.g. instruction base name `"interleaver"` but printed syntax mnemonic `"intlvr"`, which is relevant when tracing enum-to-text mappings.
