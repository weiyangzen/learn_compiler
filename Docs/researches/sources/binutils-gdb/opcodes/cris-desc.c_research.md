# Research: sources/binutils-gdb/opcodes/cris-desc.c

Source group: `group-000540-33465129ca22`
Grouped report: `Docs/researches/groups/group-000540-33465129ca22_research.md`

## `sources/binutils-gdb/opcodes/cris-desc.c`
- Purpose: CGEN-generated CRIS CPU descriptor implementation. It materializes attribute tables, keyword tables, hardware/ifield/operand/instruction tables, and the `cris_cgen_cpu_open` lifecycle used by generic CGEN consumers.
- Important symbols: `cris_cgen_*_attr_table`, `cris_cgen_isa_table`, `cris_cgen_mach_table`, keyword tables like `cris_cgen_opval_*`, structural tables like `cris_cgen_hw_table`, `cris_cgen_ifld_table`, `cris_cgen_operand_table`, `cris_cgen_insn_table`, and the builder/open/close functions (`build_*`, `cris_cgen_rebuild_tables`, `cris_cgen_cpu_open`, `cris_cgen_cpu_close`).
- Dependencies: CGEN core types/macros from `cris-desc.h` and `cris-opc.h`, plus `bfd.h`, `opintl.h`, `xregex.h`, and libiberty allocation helpers. This file is generated around the CRIS ISA description, not handwritten assembler logic.
- Integration role: generic assembler/disassembler/simulator code can open a CRIS CPU descriptor with selected machine bits and endian settings, then query hardware, operands, ifields, and instruction metadata through CGEN tables.
- Risks: generated file, so manual edits are not durable. Instruction selection is intentionally not filtered by mach in `build_insn_table`, which preserves diagnostics but means consumers must still perform version checks elsewhere. `cris_cgen_cpu_open` aborts on missing endianness, and allocation-heavy table construction assumes `xmalloc`-style fatal behavior.
- Study notes: hardware and operand tables are filtered by selected machine mask, while instruction bases are kept wholesale. `cris_cgen_rebuild_tables` is the key routine that derives per-open descriptor state from chosen ISA/mach bitsets.
