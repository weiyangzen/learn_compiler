# Research: sources/bpf-next/tools/power/cpupower/Makefile

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/Makefile`
Purpose: main build/install system for `cpupower`, `libcpupower`, optional translations, and optional `cpufreq-bench`.

Important symbols/configuration: configurable knobs include `DEBUG`, `V`, `NLS`, `CPUFREQ_BENCH`, `STATIC`, `SYSTEMD`; builds shared or static `libcpupower`; uses `version-gen.sh`; installs CLI, library, headers, bash completion, service files, and man pages; language catalogs come from `po/*.po`.

Dependencies: gcc/binutils, optional gettext tools, `-lpci`, `-lrt`, and local lib/utils sources.

Integration role: central packaging logic for all cpupower userland pieces.

Risks/study notes: build behavior changes a lot with `STATIC` and `DEBUG`; install/uninstall paths are hand-maintained and could drift; some uninstall paths look stale (`${bindir}/utils/cpupower`).
