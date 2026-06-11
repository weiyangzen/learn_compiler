# Research: sources/bpf-next/drivers/acpi/acpica/extrace.c

Source group: `group-001024-cc18feaa9766`
Grouped report: `Docs/researches/groups/group-001024-cc18feaa9766_research.md`

## `sources/bpf-next/drivers/acpi/acpica/extrace.c`
- Purpose: implements interpreter tracing for methods and opcodes under debug builds.
- Important symbols/config: global `acpi_gbl_trace_method_object` tracks active traced method; `acpi_ex_interpreter_trace_enabled` honors `ACPI_TRACE_ENABLED`, optional pathname filtering, and oneshot mode; trace output uses `ACPI_TRACE_POINT`.
- Dependencies/integration: integrates with namespace pathname generation, parser objects, and global debug level/layer state.
- Risks/study notes: tracing mutates global debug masks while a traced method is active, so nested or concurrent tracing expectations should be checked elsewhere. Argument tracing only knows integers and strings; other objects print as `Unknown`.
