# Research: sources/binutils-gdb/opcodes/xstormy16-desc.c

Source group: `group-000582-e3963a016aba`
Grouped report: `Docs/researches/groups/group-000582-e3963a016aba_research.md`

## `sources/binutils-gdb/opcodes/xstormy16-desc.c`
- Purpose: CGEN-generated CPU description implementation for xstormy16: attributes, keyword tables, hardware/ifield/operand/instruction metadata, and CPU descriptor construction.
- Important symbols: attribute tables, keyword tables like `xstormy16_cgen_opval_gr_names`, hardware/ifield/operand tables, `xstormy16_cgen_insn_table`, `xstormy16_cgen_cpu_open`, `xstormy16_cgen_rebuild_tables`, and `xstormy16_cgen_cpu_close`.
- Dependencies/config: depends on CGEN core types from `opcode/cgen.h`, BFD endianness/arch lookup, `xstormy16-opc.h`, regex cleanup, and generated enums/macros from the matching header.
- Integration role, risks, study notes: this is the central metadata source that both assembler and disassembler consume; table rebuild filters hardware/operands by mach/isa but intentionally keeps all instructions to preserve better diagnostics; memory ownership is manual and spread across open/close paths, so lifetime bugs would show up as stale descriptor reuse or leaked keyword/regex state.
