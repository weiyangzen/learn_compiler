# Research: sources/bpf-next/arch/powerpc/perf/hv-gpci.h

Source group: `group-000839-38258da2f174`
Grouped report: `Docs/researches/groups/group-000839-38258da2f174_research.md`

## `sources/bpf-next/arch/powerpc/perf/hv-gpci.h`
- Purpose: generated-interface wrapper for the GPCI PMU.
- Important symbols/config: defines `COUNTER_INFO_VERSION_CURRENT`, capability mask bits, then includes `req-gen/perf.h` with `REQUEST_FILE`, `NAME_LOWER`, `NAME_UPPER`, and `ENABLE_EVENTS_COUNTERINFO_V6`.
- Dependencies: depends on the req-gen framework and `hv-gpci-requests.h`.
- Integration role: produces the generated types, assertions, event attribute arrays, and helper constants consumed by `hv-gpci.c` and `hv-common.c`.
- Risks: generated API shape is hidden here; changes to the generator contract can silently affect all consumers.
- Study notes: this header is the bridge between the declarative request list and concrete C symbols like `hv_gpci_event_attrs`.
