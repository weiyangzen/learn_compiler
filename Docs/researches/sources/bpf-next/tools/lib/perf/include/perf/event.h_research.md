# Research: sources/bpf-next/tools/lib/perf/include/perf/event.h

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/perf/include/perf/event.h`
Defines libperf’s user-space view of perf ring-buffer records and file-format records, centered on `union perf_event` plus many ABI-shaped `struct perf_record_*` payloads. Key integration points are Linux UAPI headers (`linux/perf_event.h`, `linux/bpf.h`), versioned schedstat includes, flexible-array records, packed CPU-map encoding, and helpers like `event_contains()` / `perf_record_header_attr_id()`; the main risk is strict layout/size compatibility, especially around `header.size`, unions, packed structs, variable-length tails, and architecture-independent serialization.
