# Research: sources/binutils-gdb/gprofng/common/hwc_cpus.h

Source group: `group-000456-1aa00e272930`
Grouped report: `Docs/researches/groups/group-000456-1aa00e272930_research.md`

## `sources/binutils-gdb/gprofng/common/hwc_cpus.h`
- Purpose: CPU-identification catalog for hardware-counter support, including CPU info structure, counter-register helpers, and numeric CPU version IDs.
- Important symbols/config: `cpu_info_t`; `read_cpuinfo()`; `MAX_PICS` hard-limits simultaneous counters to 20; `regno_t`, `REGNO_ANY`, `REGNO_INVALID`, and `REG_LIST_*` helpers; large block of `CPC_*` CPU IDs for SPARC, Intel, AMD, Fujitsu, Arm; AMD/Arm/RISC-V vendor/model enums; `LIBCPC2_CPU_LOOKUP_LIST` maps CPU description strings to stable IDs.
- Dependencies: standalone header, but intended for use by HWC discovery/binding code. Comments explicitly say changing numeric IDs can make older experiments unreadable.
- Integration role: stable compatibility layer between CPU detection, event tables, and experiment replay/post-processing. `hwcdrv_lookup_cpuver()` in `hwcdrv.c` consumes `LIBCPC2_CPU_LOOKUP_LIST`.
- Risks: string-prefix lookup against `LIBCPC2_CPU_LOOKUP_LIST` is fragile if implementation names drift. The header mixes architecture families and vendor enums in one namespace, so consumers must know which constants are comparable. `char *` fields in `cpu_info_t` imply ownership/lifetime questions not described here.
- Study notes: this file is effectively part of the experiment ABI because `cpcN_cpuver` values persist across collection and analysis.
