# Research: sources/bpf-next/drivers/acpi/acpica/dbdisply.c

Source group: `group-001020-30c73c2c3035`
Grouped report: `Docs/researches/groups/group-001020-30c73c2c3035_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dbdisply.c`
- Purpose: debugger display/introspection commands for raw objects, parser ops, currently executing method state, result stacks, GPE structures, and installed handlers.
- Important symbols: `acpi_db_decode_and_display_object`, `acpi_db_display_method_info`, `acpi_db_display_locals`, `acpi_db_display_results`, `acpi_db_display_calling_tree`, `acpi_db_display_gpes`, `acpi_db_display_handlers`.
- Dependencies/integration: ties together namespace lookup, parser opcode info (`acpi_ps_get_opcode_info`), interpreter walk state access, executor dump helpers, event/GPE internals, and handler lists.
- Risks: many commands accept raw addresses and dump memory if the descriptor type is unknown; safety depends on `acpi_os_readable`. The method-info walk counts from parse-tree topology, so incorrect parent/next links would skew debugger output.
- Study notes: the GPE and handler displays provide a good map of ACPICA event plumbing, including how dispatch type bits in `gpe_event_info->flags` determine method, handler, notify-list, or raw-handler behavior.
