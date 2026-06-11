# Research: sources/binutils-gdb/sim/ppc/gen-itable.c

Source group: `group-000638-cc2c80eeabe3`
Grouped report: `Docs/researches/groups/group-000638-cc2c80eeabe3_research.md`

## `sources/binutils-gdb/sim/ppc/gen-itable.c`
- Purpose/integration: generates an instruction metadata table (`itable`) and enum indices for all decoded instructions, using `insn_table_traverse_insn`.
- Important symbols/risks/study notes: `gen_itable_h` emits `itable_index` and `itable_info`; `gen_itable_c` emits the table body with format/form/flags/mnemonic/name/file/line. This table is later used by semantic monitoring and diagnostics, so traversal order stability matters for ABI-like enum identity.
