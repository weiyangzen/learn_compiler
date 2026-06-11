# Research: sources/bpf-next/drivers/net/ethernet/mscc/ocelot_vcap.h

Source group: `group-002600-cf3392c24524`
Grouped report: `Docs/researches/groups/group-002600-cf3392c24524_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_vcap.h`
- Purpose: Public local header for the Ocelot VCAP subsystem.
- Important symbols/configuration: Exposes `OCELOT_POLICER_DISCARD`, `ocelot_vcap_filter_stats_update()`, `ocelot_vcap_init()`, and `ocelot_setup_tc_cls_flower()`.
- Dependencies: Pulls in `ocelot.h`, SoC VCAP definitions, and `flow_offload.h`.
- Integration role: Small bridge header between generic Ocelot driver code and the VCAP implementation.
- Risks: Minimal; API surface is intentionally narrow.
- Study notes: The interesting behavior lives in `ocelot_vcap.c`; this header mostly marks what other driver units are expected to call.
