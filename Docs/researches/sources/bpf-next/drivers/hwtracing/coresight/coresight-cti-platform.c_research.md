# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-cti-platform.c

Source group: `group-001901-0268a5f76424`
Grouped report: `Docs/researches/groups/group-001901-0268a5f76424_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-cti-platform.c`
- Purpose: Parses firmware description for CTI trigger connections and builds the CTI-side connection model used by the core and sysfs layers.
- Important symbols: architectural defaults for Arm v8 connections (`NR_V8PE_IN_SIGS`, `NR_V8PE_OUT_SIGS`, `NR_V8ETM_INOUT_SIGS`); `cti_plat_create_v8_connections()` creates standard PE/ETM mappings; `cti_plat_create_connection()` parses implementation-defined `trig-conns` child nodes.
- Dependencies: OF/fwnode APIs, DT binding property names, `cti_allocate_trig_con()`, `cti_add_connection_entry()`, and `coresight_find_csdev_by_fwnode()`.
- Integration role: `coresight_cti_get_platform_data()` returns minimal `coresight_platform_data` for registration but, more importantly, populates `drvdata->ctidev` trigger connection lists and filter masks before the CTI device is registered.
- Risks/study notes: the code treats missing fwnode as fatal; signal-type arrays default unspecified entries to `GEN_IO`; one connection node can also set output filter bits affecting runtime attach behavior.
