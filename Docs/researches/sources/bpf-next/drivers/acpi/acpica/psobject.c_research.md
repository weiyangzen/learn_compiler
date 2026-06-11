# Research: sources/bpf-next/drivers/acpi/acpica/psobject.c

Source group: `group-001026-4b39f553a345`
Grouped report: `Docs/researches/groups/group-001026-4b39f553a345_research.md`

## `sources/bpf-next/drivers/acpi/acpica/psobject.c`
- Purpose: opcode recognition and parse-object creation/completion glue between raw AML bytes and the dispatcher.
- Important symbols: `acpi_ps_get_aml_opcode()`, `acpi_ps_build_named_op()`, `acpi_ps_create_op()`, `acpi_ps_complete_op()`, `acpi_ps_complete_final_op()`.
- Dependencies/integration: uses opcode metadata (`acpi_ps_get_opcode_info()`), parse-arg helpers, namespace/dispatcher callbacks, and parse-tree deletion. Named-op creation delegates name resolution/cataloging to `descending_callback`.
- Risks: unknown opcode handling differs by pass and by disassembler build; normal builds may skip bad opcodes and continue. Error cleanup for namespace-affecting ops explicitly removes `Region`/`DataRegion` nodes, showing that parse failures can leave partially created namespace state.
- Study notes: this file is where parser control exceptions (`AE_CTRL_*`) are translated into stack manipulations and parse-tree cleanup. The named-op path is especially important because it interleaves parsing with namespace creation/lookup.
