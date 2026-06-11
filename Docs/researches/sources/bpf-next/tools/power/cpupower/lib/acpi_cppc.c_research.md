# Research: sources/bpf-next/tools/power/cpupower/lib/acpi_cppc.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/lib/acpi_cppc.c`
Purpose: libcpupower helper for reading ACPI CPPC metrics from sysfs.

Important symbols/configuration: `acpi_cppc_value_files[]` maps enum values to files such as `highest_perf`, `nominal_freq`, `wraparound_time`; `acpi_cppc_get_data()` reads and parses an unsigned long.

Dependencies: `cpupower_intern.h` for sysfs helpers/path constants and `acpi_cppc.h` for enum definitions.

Integration role: exposes CPPC information to higher-level cpupower features without duplicating sysfs parsing.

Risks/study notes: returns `0` for both legitimate zero values and errors; `errno` is not reset before `strtoull`, so stale `ERANGE` could mislead parsing if earlier code set it.
