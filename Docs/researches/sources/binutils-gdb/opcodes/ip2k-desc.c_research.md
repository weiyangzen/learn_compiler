# Research: sources/binutils-gdb/opcodes/ip2k-desc.c

Source group: `group-000553-f41ecdda9615`
Grouped report: `Docs/researches/groups/group-000553-f41ecdda9615_research.md`

## `sources/binutils-gdb/opcodes/ip2k-desc.c`
- Machine-generated CGEN descriptor implementation for the IP2K target. It materializes the architecture metadata that libopcodes/GDB use to open a CPU description, select mach/ISA variants, and build hardware/operand/instruction tables at runtime.
- Important data tables: attribute tables (`ip2k_cgen_*_attr_table`), ISA/machine tables (`ip2k_cgen_isa_table`, `ip2k_cgen_mach_table`), register keyword table (`ip2k_cgen_opval_register_names`), hardware table, instruction-field table, operand table, and the base instruction table `ip2k_cgen_insn_table`.
- Notable configuration: IP2K is modeled as fixed 16-bit instructions; machines are `ip2022` and `ip2022ext`; operands like `addr16cjp`, `fr`, `lit8`, `reti3` are wired to specific bitfields. Several instruction attributes matter to control-flow tooling, especially `UNCOND_CTI`, `SKIP_CTI`, and `EXT_SKIP_INSN`.
- Integration role: `ip2k_cgen_cpu_open` allocates `CGEN_CPU_TABLE`, resolves mach names through BFD names, enforces explicit endianness, rebuilds the selected tables, and returns a descriptor consumed by assembler/disassembler code. `ip2k_cgen_cpu_close` frees generated regexes and table storage.
- Risks/study notes: instruction filtering is intentionally deferred, so `build_insn_table` includes all instructions and later code must enforce mach support; several register keywords share numeric values (for example capture/compare aliases), so name round-trips are not unique; error handling is hard `abort()` on bad open arguments or missing endianness, which is acceptable for internal tool plumbing but unforgiving.
