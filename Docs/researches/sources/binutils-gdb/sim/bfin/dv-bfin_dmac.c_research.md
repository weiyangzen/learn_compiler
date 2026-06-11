# Research: sources/binutils-gdb/sim/bfin/dv-bfin_dmac.c

Source group: `group-000596-5a15d2cdf833`
Grouped report: `Docs/researches/groups/group-000596-5a15d2cdf833_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_dmac.c`
Models the Blackfin DMA controller as the parent/router around per-channel DMA devices. The key logic is `bfin_dmac_get_peer()` for resolving a channel’s peripheral/MDMA peer from `pmap`, `bfin_dmac_default_pmap()` for default channel mapping, `bfin_dmac_port_event()` for converting peripheral requests into DMA channel interrupts, and `bfin_dmac_finish()` for selecting hardcoded port/mapping tables by `type` and DMAC index. It depends on the simulator hardware tree (`hw_*`, `sim_hw_io_read_buffer`, `dv_get_bus_num`) and integrates by wiring named peripheral ports to DMA children and then up to the SIC; the main risks are the large hardcoded family tables, unsupported port-muxed channels called out by `XXX`, and abort-heavy behavior on invalid `type`/`pmap` assumptions.
