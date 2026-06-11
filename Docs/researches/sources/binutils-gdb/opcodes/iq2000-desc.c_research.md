# Research: sources/binutils-gdb/opcodes/iq2000-desc.c

Source group: `group-000553-f41ecdda9615`
Grouped report: `Docs/researches/groups/group-000553-f41ecdda9615_research.md`

## `sources/binutils-gdb/opcodes/iq2000-desc.c`
- Generated runtime descriptor implementation for IQ2000/IQ10. It instantiates the full machine/ISA metadata, operand and field tables, keyword registers, and the large instruction base table used by assembler/disassembler code.
- Important symbols: keyword table `iq2000_cgen_opval_gr_names`, hardware/ifield/operand tables, multi-ifield definitions (`IQ2000_F_RD_RS_MULTI_IFIELD`, etc.), the large `iq2000_cgen_insn_table`, and CPU lifecycle functions `iq2000_cgen_cpu_open` / `iq2000_cgen_cpu_close`.
- Configuration highlights: one 32-bit ISA with two machine variants (`iq2000`, `iq10`), extensive instruction attributes for delay slots, yield instructions, even-register constraints, and register-usage hints. Virtual operands such as `rd-rs` and `rt-rs` are modeled as multi-ifields spanning multiple physical fields.
- Integration role: the descriptor drives later opcode, assembler, and disassembler logic by selecting hardware and operand subsets for the chosen mach while exposing all instruction bases for later support checks.
- Risks/study notes: as in IP2K, instruction selection is intentionally not filtered during `build_insn_table`, so unsupported instructions still exist in the table and must be screened later; aliases are pervasive (`NO_DIS|ALIAS` helper forms alongside canonical forms), making it important to distinguish textual convenience from real encodings.
