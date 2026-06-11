# Research: sources/bpf-next/tools/power/cpupower/lib/cpupower_intern.h

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/lib/cpupower_intern.h`
Purpose: internal libcpupower utility header.

Important symbols/configuration: `PATH_TO_CPU`, `MAX_LINE_LEN`, `SYSFS_PATH_MAX`; declarations for path validation and sysfs read/write helpers.

Dependencies: intended for internal library compilation, not external consumers.

Integration role: shared constant/function hub used across `cpufreq.c`, `cpuidle.c`, `acpi_cppc.c`, and `cpupower.c`.

Risks/study notes: `SYSFS_PATH_MAX 255` is a hardcoded local limit, not the system `PATH_MAX`.
