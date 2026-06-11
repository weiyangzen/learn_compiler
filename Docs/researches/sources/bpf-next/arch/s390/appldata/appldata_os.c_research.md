# Research: sources/bpf-next/arch/s390/appldata/appldata_os.c

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/appldata/appldata_os.c`
- Purpose: appldata producer for OS/process/load/CPU-time statistics, including per-CPU samples.
- Important symbols: packed `struct appldata_os_per_cpu` and flexible-array `struct appldata_os_data`; `appldata_get_os_data()` fills load averages, runnable/iowait/thread counts, and per-CPU `kcpustat`; it may update `ops.size` dynamically when online CPU count changes.
- Dependencies: scheduler/loadavg/cpustat APIs, `for_each_online_cpu()`, appldata DIAG calls, and base registration.
- Integration/risk/study notes: dynamic record resizing while active is the unusual part; the code restarts/stops DIAG collection around size changes, which is protocol-sensitive and failure-prone if consumers assume fixed-size records.
