# Research: sources/bpf-next/include/trace/misc/rdma.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/misc/rdma.h`
- Purpose: shared symbolic printers for RDMA verbs, CM, and completion-status tracepoints.
- Important symbols/config: macro lists export enums for `ib_event_type`, `ib_wc_status`, `ib_cm_event_type`, and `rdma_cm_event_type`; corresponding `rdma_show_*` helpers generate symbolic output tables.
- Dependencies/integration: intended as a shared include for RDMA trace event headers.
- Risks/study notes: these lists shadow upstream enum namespaces; any mismatch with verb-layer headers would directly affect trace decoding.
