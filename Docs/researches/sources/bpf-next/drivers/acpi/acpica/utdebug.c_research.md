# Research: sources/bpf-next/drivers/acpi/acpica/utdebug.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utdebug.c`
Purpose: debug print, raw print, function trace, stack-depth tracking, and interpreter tracepoint support under `ACPI_DEBUG_OUTPUT`. Key symbols: `acpi_debug_print`, `acpi_debug_print_raw`, `acpi_ut_trace*`, `acpi_ut_exit*`, `acpi_trace_point`, plus function-name trimming and stack-pointer trackers. Dependencies: debug level/layer globals, OS printf/thread ID, interpreter trace hook `acpi_ex_trace_point`, optional system tracer. Integration role: central debug/trace infrastructure used by ACPICA macros across subsystems. Risks/study notes: thread switches reset nesting level; stack-pointer globals intentionally store addresses of locals for relative-stack-depth tracking and require compiler-warning suppressions.
