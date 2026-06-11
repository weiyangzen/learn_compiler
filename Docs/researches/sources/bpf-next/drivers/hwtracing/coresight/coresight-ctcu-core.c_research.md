# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-ctcu-core.c

Source group: `group-001901-0268a5f76424`
Grouped report: `Docs/researches/groups/group-001901-0268a5f76424_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-ctcu-core.c`
- Purpose: Qualcomm CTCU helper driver that programs per-ETR ATID bitmaps so a TMC control unit filters trace streams by trace ID.
- Important symbols: `CTCU_ATID_REG_OFFSET()`/`CTCU_ATID_REG_BIT()` compute the 128-bit per-ETR bitmap layout; `sa8775p_cfgs` provides SoC-specific ETR ATID offsets; `__ctcu_set_etr_traceid()` refcounts trace IDs per port and toggles the backing bit only on first enable/last disable.
- Integration role: registered as a CoreSight helper subtype `CORESIGHT_DEV_SUBTYPE_HELPER_CTCU`; enable/disable hooks inspect `path->trace_id` and the active sink port to program filtering automatically when a trace path is enabled.
- Dependencies: depends on CoreSight path/sink APIs, trace ID validity macros, runtime PM, DT match data, and helper registration.
- Risks/study notes: the port lookup is derived from helper-side input connections via `ctcu_get_active_port()`; if topology metadata is wrong, ATID programming fails. `traceid_refcnt` is `u8`, so repeated enables beyond 255 would wrap.
