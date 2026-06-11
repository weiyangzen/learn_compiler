# Research: sources/binutils-gdb/opcodes/epiphany-desc.c

Source group: `group-000542-072a6d41a106`
Grouped report: `Docs/researches/groups/group-000542-072a6d41a106_research.md`

## `sources/binutils-gdb/opcodes/epiphany-desc.c`
- Purpose: CGEN-generated Epiphany machine description and runtime CPU-table builder.
- Important symbols/configuration: Attribute tables (`epiphany_cgen_*_attr_table`), ISA/mach tables, register keyword tables (`epiphany_cgen_opval_*`), hardware/ifield/operand/instruction tables, multi-ifield definitions for split virtual operands, CPU descriptor lifecycle (`epiphany_cgen_cpu_open`, `_open_1`, `_close`), and rebuild helpers (`build_hw_table`, `build_ifield_table`, `build_operand_table`, `build_insn_table`, `epiphany_cgen_rebuild_tables`).
- Dependencies: Built on CGEN core types/macros from `epiphany-desc.h` and `opcode/cgen.h`, plus regex cleanup and libiberty allocation.
- Integration role: This is the generated declarative backbone for Epiphany assembler/disassembler behavior. `epiphany-asm.c` and `epiphany-dis.c` both open CPU descriptors and consume these tables.
- Risks: Generated tables are dense and index-sensitive; many structures depend on enum values matching table positions. Instruction/operand support filtering depends on mach/isa bitsets and correct rebuild logic.
- Study notes: Virtual multi-ifields model split encodings like 16-bit immediates assembled from multiple bit ranges (`IMM8` + `IMM_27_8`) and 6-bit register numbers split across “x” and base fields.
