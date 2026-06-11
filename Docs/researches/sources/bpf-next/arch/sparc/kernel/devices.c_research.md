# Research: sources/bpf-next/arch/sparc/kernel/devices.c

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/kernel/devices.c`
Purpose: initial PROM device-tree scan for CPU nodes and early auxiliary hardware on 32-bit SPARC. Important symbols: CPU-node search helpers (`cpu_find_by_instance`, `cpu_find_by_mid`, `cpu_get_hwmid`) and `device_scan()` calling `auxio_probe()`/`auxio_power_probe()`. Integration/risk/study: this is early boot enumeration code tied to PROM tree structure; it special-cases `sun4m` and `sun4d` CPU-ID properties and halts if a boot CPU node cannot be found in the non-SMP path.
