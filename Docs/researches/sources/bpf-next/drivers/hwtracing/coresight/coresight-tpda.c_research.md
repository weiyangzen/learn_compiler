# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-tpda.c

Source group: `group-001904-52fab8b140af`
Grouped report: `Docs/researches/groups/group-001904-52fab8b140af_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-tpda.c`
- Purpose: Qualcomm TPDA (Trace, Profiling & Diagnostic Aggregator) link/merger driver. It discovers connected TPDM dataset element sizes, configures per-port packetization, and exposes runtime knobs via sysfs.
- Important symbols: `tpda_get_element_size()` recursive topology walk, `tpda_enable_pre_port()`, `tpda_enable_port()`, per-port refcounting via `in->dest_refcnt`, sysfs attributes for trigger/frequency/sync/flush control.
- Dependencies/integration: depends on CoreSight connection graph (`pdata->in_conns`), TPDM type detection from `coresight-tpdm.h`, shared trace-ID allocator, and register definitions in `coresight-tpda.h`.
- Risks/study notes: correctness depends on the topology walk finding at most one TPDM element-size source per port; multiple TPDMs return `-EEXIST`. Many sysfs writes only cache state in `drvdata` and do not touch hardware until the next enable.
