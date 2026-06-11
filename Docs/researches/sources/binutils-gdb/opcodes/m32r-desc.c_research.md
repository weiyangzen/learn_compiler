# Research: sources/binutils-gdb/opcodes/m32r-desc.c

Source group: `group-000560-d86ebf2ba4b3`
Grouped report: `Docs/researches/groups/group-000560-d86ebf2ba4b3_research.md`

## `sources/binutils-gdb/opcodes/m32r-desc.c`
Purpose: generated architecture descriptor for M32R. It defines machine/ISA metadata, register keyword tables, hardware/ifield/operand/instruction tables, and CPU descriptor construction/destruction.

Important symbols/configuration: attribute tables (`m32r_cgen_*_attr_table`), keyword tables for GPRs/control registers/accumulators, `m32r_cgen_hw_table`, `m32r_cgen_ifld_table`, `m32r_cgen_operand_table`, and the large `m32r_cgen_insn_table`. Runtime entry points are `m32r_cgen_cpu_open`, `m32r_cgen_cpu_open_1`, `m32r_cgen_cpu_close`, and `m32r_cgen_rebuild_tables`.

Dependencies: CGEN core types and bitsets, `xmalloc`, error reporting via `opcodes_error_handler`, and consumers in asm/disassembler/builder code that expect these tables.

Integration role: this is the shared static data model for the whole M32R CGEN stack. `cpu_open` selects mach/isa/endian, computes instruction-size properties, filters hardware and operand tables by mach bits, and allocates instruction entries used later by `m32r-opc.c`, `m32r-asm.c`, and `m32r-dis.c`.

Risks: the code intentionally keeps all instructions in the instruction table even when mach/isa filtering would exclude some, to preserve better diagnostics; that means unsupported instructions may still interact with filtered operand/hardware tables. Global one-time init and heap-backed tables imply process-global state and manual lifetime management.

Study notes: this file is the best map of variant support. It shows which features are base M32R vs `m32rx`/`m32r2`, and it exposes instruction attrs like `COND-CTI`, `RELAXED`, `SPECIAL`, and pipeline classes.
