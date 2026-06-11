# Research: sources/bpf-next/arch/powerpc/perf/hv-gpci-requests.h

Source group: `group-000839-38258da2f174`
Grouped report: `Docs/researches/groups/group-000839-38258da2f174_research.md`

## `sources/bpf-next/arch/powerpc/perf/hv-gpci-requests.h`
- Purpose: declarative source file for hypervisor GPCI request schemas and exposed counters.
- Important symbols/config: each block defines `REQUEST_NAME`, numeric request id, and `REQUEST_IDX_KIND`, then uses `REQUEST(...)` with `__field/__count/__array`; gated `ENABLE_EVENTS_COUNTERINFO_V6` sections control older event exposure.
- Dependencies: consumed by the req-gen framework via `req-gen/_begin.h` / `_end.h` and later by `hv-gpci.h`.
- Integration role: acts as the source of truth for generated event metadata, request structs, and sysfs event strings for `hv_gpci`.
- Risks: comments note spec ambiguity (`system_tlbie_count_and_time` offset FIXME) and version skew; mistakes here propagate into generated ABI-facing code.
- Study notes: request `0x40` (`system_performance_capabilities`) is especially important because `hv-common.c` uses it for capability probing.
