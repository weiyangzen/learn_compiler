# Research: sources/binutils-gdb/config/ax_count_cpus.m4

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/ax_count_cpus.m4`
Purpose: determine logical CPU count for parallel build tuning.

Important symbols/configuration: `AX_COUNT_CPUS`; sets `CPU_COUNT` and optional caller actions. Dependencies: `getconf`, `nproc`, `lscpu`, `sysctl`, `psrinfo`, `/proc`, Windows registry pseudo-files, `$host_os`, `egrep`. Integration role: provides a portable-ish CPU count for configure-time decisions or generated make variables. Risks/study notes: probe order prefers generic tools first, then OS-specific fallbacks; results reflect available logical CPUs, not physical cores; shell arithmetic/error suppression is important here.
