# Research: sources/bpf-next/arch/sparc/kernel/perf_event.c

Source group: `group-000890-4b9d8396e711`
Grouped report: `Docs/researches/groups/group-000890-4b9d8396e711_research.md`

## `sources/bpf-next/arch/sparc/kernel/perf_event.c`
- Purpose: sparc64 PMU driver for Linux perf, including event encoding, scheduling constraints, overflow handling, callchain capture, and coordination with the NMI watchdog.
- Important symbols: `struct cpu_hw_events` tracks per-CPU active events and software PCR images; `struct sparc_pmu` describes per-chip PMU behavior; large `*_event_map` and `*_cache_map` tables encode supported events; `sparc_check_constraints()` handles dual-counter conflict logic on older chips; `sparc_pmu_*` implement PMU add/del/start/stop/read/txn hooks; `perf_event_nmi_handler()` processes counter overflows from NMI context.
- Dependencies/config: depends on `pcr_ops` from `pcr.c`, die notifier/NMI infrastructure, perf core APIs, stack walking helpers, and chip-type string `sparc_pmu_type`.
- Integration role: registers the `"cpu"` PMU at `pure_initcall`, then serves as the architecture perf backend with per-chip behavior selected at boot.
- Risks: older PMUs share a single PCR for two counters, forcing awkward “nop event” programming and common exclude-mask requirements; scheduling conflicts are manually resolved; hypervisor tracing is intentionally unsupported on Niagara4/M7 precise overflow paths.
- Study notes: PMU support is split between pre-T4 dual-counter shared-PCR designs and T4+/M7 multi-PCR designs; `perf_event_grab_pmc()` stops the NMI watchdog before perf starts using counters.
