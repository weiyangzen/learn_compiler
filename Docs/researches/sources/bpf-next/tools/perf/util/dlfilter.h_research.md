# Research: sources/bpf-next/tools/perf/util/dlfilter.h

Source group: `group-004550-754b3e0f2853`
Grouped report: `Docs/researches/groups/group-004550-754b3e0f2853_research.md`

## `sources/bpf-next/tools/perf/util/dlfilter.h`
- Purpose: internal host-side declaration of the dlfilter lifecycle and per-callback execution context.
- Key pieces: `struct dlfilter` stores plugin handles, exported function pointers, current event/sample/machine context, and cached `perf_dlfilter_*` wrapper structs; inline wrappers dispatch `filter_event` and `filter_event_early`.
- Dependencies/integration: used by perf script/session code to start filters, invoke them per sample, and clean up.
- Risks/study notes: this is not the plugin ABI itself, but the perf-side control object; many fields are transient and valid only during callback execution.
