# Research: sources/bpf-next/include/uapi/linux/perf_event.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/perf_event.h`
Purpose: primary perf userspace ABI covering event type IDs, attr configuration, sampling formats, record layouts, control ioctls, mmap metadata, branch records, and memory-source encodings. The central integration symbols are `struct perf_event_attr` with explicit size-version constants, `struct perf_event_mmap_page`, record/type enums (`PERF_RECORD_*`, `perf_type_id`, `perf_hw_id`, `perf_event_sample_format`), and `PERF_EVENT_IOC_*`. Risks/study: this is one of the most compatibility-sensitive Linux ABIs because it mixes bitfields, unions, endian-conditioned layouts, variable-length record payloads, and attr-size negotiation for forward/backward compatibility.
