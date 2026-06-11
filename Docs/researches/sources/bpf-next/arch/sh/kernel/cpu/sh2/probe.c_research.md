# Research: sources/bpf-next/arch/sh/kernel/cpu/sh2/probe.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh2/probe.c`
SH-2 CPU probing. It fills `boot_cpu_data` for SH7619, optionally scans DT for J2 cache/MMIO state, enables J2 cache control, marks `CPU_HAS_CAS_L` for J2, and otherwise declares SH-2 combined-cache behavior by copying dcache into icache. Integration is with `cpu_init()`; incorrect cache geometry here cascades into cache flush/init bugs.
