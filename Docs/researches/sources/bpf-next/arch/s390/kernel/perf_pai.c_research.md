# Research: sources/bpf-next/arch/s390/kernel/perf_pai.c

Source group: `group-000869-2e0364a52806`
Grouped report: `Docs/researches/groups/group-000869-2e0364a52806_research.md`

## `sources/bpf-next/arch/s390/kernel/perf_pai.c`
Purpose: implements Processor Activity Instrumentation PMUs for crypto counters (`pai_crypto`) and NNPA/extension counters (`pai_ext`), supporting both counting and schedule-driven sampling.

- The main abstraction is `struct pai_pmu`, which describes each PMU’s facility number, counter namespace base, number of available/named counters, sysfs group, and callback table. `pai_pmu[]` contains two entries: crypto and extension.
- Per-CPU runtime state lives in dynamically allocated `pai_map` objects referenced via per-CPU `pai_root[idx].mapptr`. Each map holds counter storage, a compact `save` buffer for non-zero deltas, active-event tracking, optional PAI extension control block, and sampling event lists.
- Event init path (`pai_event_init`, `paicrypt_event_init`, `paiext_event_init`) validates counter ranges and mode restrictions, allocates storage per CPU or across online CPUs, and for sampling forces `sample_period=1`, disables inheritance, enables sched callbacks, and requests raw sample payloads.
- Counting reads use `pai_read()` with PMU-specific `*_getall()` accessors. Sampling snapshots counter pages at start and later computes per-counter deltas in `pai_copy()`, emitting only changed counters as packed `struct pai_userdata` records through `pai_push_sample()`.
- PMU add/del controls lowcore hardware pointers and CR0 bits: crypto uses `lowcore->ccd` and `CR0_CRYPTOGRAPHY_COUNTER_BIT`; extension uses `lowcore->aicd`, `paiext_cb.acc`, and `CR0_PAI_EXTENSION_BIT`.
- System-wide and per-task sampling diverge: system-wide sampling keeps events on `syswide_list` and uses `.sched_task` to harvest on schedule-out; per-task sampling stores one active event pointer in `pai_map`.
- Sysfs event lists are generated dynamically at init by `attr_event_init()`, using counter name tables and `cpumf_events_sysfs_show()`. PMUs register with perf using dynamic type `-1`.
- Risks: lifetime management is dense, with per-CPU allocations shared across events via refcounts; sampling only supports the aggregate “ALL” event per PMU; `pai_copy()` relies on raw page layout and wraparound arithmetic, so ABI drift in mapped counter layout would be dangerous.
