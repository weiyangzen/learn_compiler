# Research: sources/binutils-gdb/opcodes/ip2k-dis.c

Source group: `group-000553-f41ecdda9615`
Grouped report: `Docs/researches/groups/group-000553-f41ecdda9615_research.md`

## `sources/binutils-gdb/opcodes/ip2k-dis.c`
- Machine-generated disassembler front-end for IP2K. It turns instruction bytes into printed assembly by combining generic CGEN decode flow with a few IP2K-specific operand printers.
- Important symbols: custom printers `print_fr`, `print_dollarhex_*`, `ip2k_cgen_print_operand`, `ip2k_cgen_init_dis`, and the exported entry point `print_insn_ip2k`.
- IP2K-specific behavior: `print_fr` decodes register/implied-address forms, printing `"(IP)"`, `"(DP)"`, or `"(SP)"` for encoded indirect modes before falling back to keyword register names or a raw `$xx` literal. Address-like operands are post-processed so `loadh`, `loadl`, `page`, and call/jump operands disassemble into assembler-friendly absolute forms.
- Integration role: `print_insn_ip2k` caches `CGEN_CPU_DESC` objects per ISA/mach/endian, initializes opcode and extraction tables, reads bytes through `disassemble_info`, hashes candidate instructions, extracts fields, and prints syntax via `print_insn_normal`.
- Risks/study notes: unknown instructions print `*unknown*`; the cache key ignores `insn_endian` even though the struct stores it, and the linked-list node never records `insn_endian`, so a caller that changes instruction endianness independently of data endianness could reuse the wrong descriptor.
