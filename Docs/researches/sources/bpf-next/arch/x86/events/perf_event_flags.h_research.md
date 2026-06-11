# Research: sources/bpf-next/arch/x86/events/perf_event_flags.h

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/events/perf_event_flags.h`
- Purpose: canonical list of architecture-specific `hw_perf_event.flags` bits for x86 perf.
- Important symbols/config: `PERF_ARCH(...)` expansions define flags such as `PEBS_LDLAT`, `EXCL`, `PEBS_CNTR`, `LARGE_PEBS`, `PEBS_VIA_PT`, `PAIR`, `TOPDOWN`, `AMD_BRS`, `ACR`, and `UNPRIVILEGED`.
- Dependencies/integration: consumed by `perf_event.h` to generate `PERF_X86_EVENT_*` enum values and compile-time assertions that the bits fit within `PERF_EVENT_FLAG_ARCH`.
- Risks/study notes: the list is part ABI/internal contract for all x86 perf backends; adding/reordering bits affects every place that inspects `event->hw.flags`.
