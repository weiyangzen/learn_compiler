# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-trace-id.c

Source group: `group-001904-52fab8b140af`
Grouped report: `Docs/researches/groups/group-001904-52fab8b140af_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-trace-id.c`
- Purpose: shared dynamic trace-ID allocator for CoreSight CPUs and system sources, including perf-session lifetime handling.
- Important symbols: default `coresight_trace_id_map`, `coresight_trace_id_alloc_new_id()`, per-CPU ID read/get/put helpers, system ID get/put helpers, `coresight_trace_id_perf_start()/perf_stop()`, and odd-ID preference for system components.
- Dependencies/integration: used by multiple CoreSight drivers (`tnoc`, `tpda`, likely ETM/STM elsewhere); relies on `struct coresight_trace_id_map` from the public CoreSight API and Linux bitmap/spinlock/per-CPU primitives.
- Risks/study notes: IDs are intentionally not freed during active perf sessions; the last perf stop releases the whole map. Legacy CPU-ID preference is preserved for compatibility, while system components prefer odd IDs to avoid those legacy slots.
