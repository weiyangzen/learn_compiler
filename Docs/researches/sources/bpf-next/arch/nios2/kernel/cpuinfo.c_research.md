# Research: sources/bpf-next/arch/nios2/kernel/cpuinfo.c

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/kernel/cpuinfo.c`
Purpose: populates runtime `cpuinfo` from devicetree and exposes `/proc/cpuinfo`. Important symbols are global `struct cpuinfo cpuinfo`, `setup_cpuinfo()`, property reads like `altr,has-*`, cache/TLB fields, and `cpuinfo_op` under `CONFIG_PROC_FS`; it depends on OF APIs and config cache-size constants. Integration role: runtime hardware capability source for cache/TLB/MMU code; risks: several properties are fatal if missing/zero, and config-vs-DT mismatches only warn.
