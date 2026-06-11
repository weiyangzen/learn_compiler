# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-ctcu.h

Source group: `group-001901-0268a5f76424`
Grouped report: `Docs/researches/groups/group-001901-0268a5f76424_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-ctcu.h`
- Purpose: Private definitions for the CTCU driver.
- Important symbols: `ETR_MAX_NUM` limits one CTCU to two ETRs; `struct ctcu_etr_config` binds an ATID register base to a port number; `struct ctcu_drvdata` holds register base, APB clock, `atid_offset[]`, and per-port/per-traceid refcounts sized by `CORESIGHT_TRACE_ID_RES_TOP`.
- Dependencies: includes `coresight-trace-id.h` for trace ID namespace sizing.
- Integration role: shared state contract between the driver core and any future extensions.
- Study notes: the stored `port_num` in `struct ctcu_etr_config` is not consumed in this visible implementation; the driver indexes offsets by array position.
