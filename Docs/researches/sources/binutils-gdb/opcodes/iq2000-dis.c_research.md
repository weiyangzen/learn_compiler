# Research: sources/binutils-gdb/opcodes/iq2000-dis.c

Source group: `group-000553-f41ecdda9615`
Grouped report: `Docs/researches/groups/group-000553-f41ecdda9615_research.md`

## `sources/binutils-gdb/opcodes/iq2000-dis.c`
- Generated disassembler front-end for IQ2000/IQ10. It wires generic CGEN decode flow to IQ2000 operand printers and exports `print_insn_iq2000`.
- Important symbols: `iq2000_cgen_print_operand`, `iq2000_cgen_init_dis`, `print_insn_normal`, `read_insn`, `print_insn`, `default_print_insn`, and `print_insn_iq2000`.
- Operand printing is mostly generic: register operands go through the keyword table, immediates print as hex/decimal via `print_normal`, and PC-relative or absolute operands defer to `disassemble_info->print_address_func`.
- Integration role: the entry point caches per-target CPU descriptors, resolves the current BFD arch/mach, initializes opcode/extraction tables, decodes instruction words via CGEN hash lookup plus extractor callbacks, and prints the matched syntax.
- Risks/study notes: like the IP2K disassembler, the CPU-descriptor cache comparison ignores `insn_endian` even though the local state tracks it, so a caller changing only instruction endianness could reuse stale decode state; unknown instructions fall back to `*unknown*` and consume `default_insn_bitsize / 8`, which assumes the selected ISA metadata is valid.
