# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-trace-id.h

Source group: `group-001904-52fab8b140af`
Grouped report: `Docs/researches/groups/group-001904-52fab8b140af_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-trace-id.h`
- Purpose: public API contract and policy comments for the CoreSight trace-ID allocator.
- Important symbols: reserved-range rules (`CORESIGHT_TRACE_ID_RES_0`, `CORESIGHT_TRACE_ID_RES_TOP`, `IS_VALID_CS_TRACE_ID()`), CPU/system allocation APIs, and perf session notifier APIs.
- Dependencies/integration: included by drivers that allocate trace IDs or manage custom `coresight_trace_id_map` instances.
- Risks/study notes: the header explains the intended allocator semantics better than the call sites do, especially the “IDs stay stable for the duration of all concurrent perf sessions” rule.
