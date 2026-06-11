# Research: sources/binutils-gdb/bfd/cpu-ia64-opc.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-ia64-opc.c`
Purpose: operand insertion/extraction implementation and the IA-64 operand descriptor table used by BFD relocation support. Important symbols: many `ins_*`/`ext_*` helpers (`ins_reg`, `ins_immu`, `ins_imms_scaled`, `ins_cnt*`, etc.) and `elf64_ia64_operands[IA64_OPND_COUNT]`. Dependencies/integration: includes `../opcodes/ia64-opc.h`; comments explain it lives in BFD to avoid libopcode/libbfd circular dependencies, and it is textually included by `cpu-ia64.c`. Risks/study notes: this file is dense and correctness-sensitive around bitfield packing, sign extension, scaling, and range validation; study the helper family first, then how the operand table maps fields.
