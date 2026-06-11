# Research: sources/binutils-gdb/opcodes/ip2k-opc.c

Source group: `group-000553-f41ecdda9615`
Grouped report: `Docs/researches/groups/group-000553-f41ecdda9615_research.md`

## `sources/binutils-gdb/opcodes/ip2k-opc.c`
- Generated opcode/macro table implementation for IP2K. It binds textual syntax, iformats, base opcode values, hashing policy, and alias macro metadata into the CGEN runtime.
- Important symbols: custom mnemonic hash `ip2k_asm_hash`, support filter `ip2k_cgen_insn_supported`, instruction format descriptors (`ifmt_*`), opcode tables (`ip2k_cgen_insn_opcode_table`, `ip2k_cgen_macro_insn_opcode_table`), and `ip2k_cgen_init_opcode_table`.
- Instruction-model highlights: many encodings share the same 16-bit base format with different opcode constants; aliases/macros include `sc`, `snc`, `sz`, `snz`, `skip`, and `skipb`. The disassembly hash is intentionally coarse and keyed from the top three bits because upper-byte variable bits make the default hash unsuitable.
- Integration role: `ip2k_cgen_init_opcode_table` attaches regexes and opcode records to both real instructions and macro instructions, then installs assembler/disassembler hash functions into `CGEN_CPU_DESC`.
- Risks/study notes: alias and real instructions often share printed mnemonics while differing in internal names, so tracing behavior usually requires checking both the descriptor table and opcode table; two visible `skip` macro opcode entries with different internal names reflect assembler aliases rather than distinct printed mnemonics.
