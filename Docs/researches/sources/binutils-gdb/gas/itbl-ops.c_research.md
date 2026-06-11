# Research: sources/binutils-gdb/gas/itbl-ops.c

Source group: `group-000210-a907ddc3f2ae`
Grouped report: `Docs/researches/groups/group-000210-a907ddc3f2ae_research.md`

## `sources/binutils-gdb/gas/itbl-ops.c`
Purpose: dynamic instruction/register table support for parsing ASCII instruction-table specs and using them to assemble/disassemble processor-specific instructions.

Important symbols/configuration: internal structs `itbl_range`, `itbl_field`, `itbl_entry`; parser entrypoints `itbl_parse`, `itbl_add_reg`, `itbl_add_insn`, `itbl_add_operand`; runtime helpers `itbl_init`, `itbl_get_*`, `itbl_assemble`, `itbl_disassemble`. Static registry `entries[e_nprocs][e_ntypes]` and `itbl_num_opcodes`.

Dependencies/integration: depends on `as.h`, `itbl-ops.h`, generated parser header `<itbl-parse.h>`, and in non-standalone mode the assembler opcode table macros/types (`ITBL_OPCODE_STRUCT`, `ITBL_OPCODES`, `ITBL_NUM_OPCODES`, `symbol_create`, `symbol_table_insert`, `reg_section`, `zero_address_frag`).

Risks: parser/runtime are permissive and string-based; operand parsing via `itbl_get_field` is simplistic. Memory ownership is mostly one-way with few frees. `apply_range`/`extract_range` assume 32-bit masks (`0xffffffff`) even though `ITBL_TYPE` is configurable, which may constrain extensibility.

Study notes: `append_insns_as_macros` bridges parsed entries into the normal GAS opcode table, treating dynamically-defined instructions like macros/opcodes depending on configuration.
