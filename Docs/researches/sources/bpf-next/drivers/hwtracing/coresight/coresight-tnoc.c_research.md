# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-tnoc.c

Source group: `group-001904-52fab8b140af`
Grouped report: `Docs/researches/groups/group-001904-52fab8b140af_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-tnoc.c`
- Purpose: Qualcomm Trace NOC / iTNoC link driver that packetizes/forwards ATB traffic and, where supported, assigns a system trace ID.
- Important symbols: `struct trace_noc_drvdata`, register bits for `TRACE_NOC_CTRL`, `TRACE_NOC_XLD`, `TRACE_NOC_SYNCR`; link ops `trace_noc_enable()/disable()` and trace-id callback `trace_noc_id()`.
- Dependencies/integration: registers as CoreSight `CORESIGHT_DEV_TYPE_LINK` with subtype `LINK_MERG`; uses `coresight_trace_id_get_system_id()` for AMBA devices, runtime PM for platform variant, and common clock helpers from `coresight-priv.h`.
- Risks/study notes: AMBA and platform variants share `_tnoc_probe()`, but only AMBA gets a real ATID; platform devices expose no `traceid` sysfs file. Hardware enable path is small and assumes simple refcount semantics, so ordering with runtime PM and clock state is worth reviewing.
