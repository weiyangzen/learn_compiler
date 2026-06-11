# Research: sources/binutils-gdb/opcodes/mt-desc.c

Source group: `group-000569-9c68bb00af3b`
Grouped report: `Docs/researches/groups/group-000569-9c68bb00af3b_research.md`

## `sources/binutils-gdb/opcodes/mt-desc.c`
- Purpose: machine-generated CGEN descriptor implementation for the `mt` target. It materializes architecture metadata: attribute tables, ISA/machine variants, hardware/register keywords, instruction fields, operands, and the base instruction catalog used by assembler/disassembler setup.
- Important symbols/configuration: `mt_cgen_ifld_table`, `mt_cgen_operand_table`, `mt_cgen_insn_table`, `mt_cgen_hw_table`, `mt_cgen_isa_table`, `mt_cgen_mach_table`; register keyword table `mt_cgen_opval_h_spr` maps `R0`..`R15` plus aliases `fp`, `sp`, `ra`, `ira`.
- CPU-open path: `mt_cgen_cpu_open` parses varargs (`CGEN_CPU_OPEN_ISAS`, `..._MACHS`, `..._BFDMACH`, endian settings), forces base mach selection, requires explicit endianness, then calls `mt_cgen_rebuild_tables`. `mt_cgen_cpu_close` frees dynamically built instruction/hardware/operand tables and compiled regexes.
- Table rebuilding/integration: `build_hw_table`, `build_ifield_table`, `build_operand_table`, and `build_insn_table` filter static descriptors into per-CPU tables. `mt_cgen_rebuild_tables` derives instruction sizes from selected ISA/mach and installs the per-target tables consumed later by `mt-opc.c`, `mt-ibld.c`, and `mt-dis.c`.
- Instruction/operand coverage: arithmetic/control-flow/load-store plus many MT-specific framebuffer/context/network instructions. Mach gating is encoded in attributes, e.g. `mul`/`muli` only on `MACH_MS1_003|MACH_MS2`, loop/dual-framebuffer operands only on `MACH_MS2`.
- Risks/study notes: this file is generated and dense; real semantic intent is mostly in table data, not control flow. `build_insn_table` intentionally includes all insns even if unsupported for the selected mach, leaving support checks to later stages; that avoids “unknown insn” regressions but means downstream code must respect mach attributes. Freeing uses casts between hardware and operand entry pointer types; safe in practice because they were allocated as pointer arrays, but easy to misread.
