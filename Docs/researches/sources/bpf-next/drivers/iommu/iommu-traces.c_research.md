# Research: sources/bpf-next/drivers/iommu/iommu-traces.c

Source group: `group-002052-122346127dc6`
Grouped report: `Docs/researches/groups/group-002052-122346127dc6_research.md`

## `sources/bpf-next/drivers/iommu/iommu-traces.c`
- Purpose: instantiates IOMMU tracepoints and exports them to GPL modules.
- Key symbols: `CREATE_TRACE_POINTS`, exported tracepoints `add_device_to_group`, `remove_device_from_group`, `attach_device_to_domain`, `map`, `unmap`, `io_page_fault`.
- Dependencies: `trace/events/iommu.h` provides the actual event definitions; this file is only the compilation/export anchor.
- Integration role: `iommu.c` emits these tracepoints around grouping, attach, map/unmap, and fault-reporting paths.
- Study note: no policy or control flow lives here; behavior is entirely in the trace event header and call sites.
