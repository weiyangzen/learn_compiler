# Research: sources/bpf-next/drivers/net/ethernet/xscale/Makefile

Source group: `group-002676-93dd8e7e51fc`
Grouped report: `Docs/researches/groups/group-002676-93dd8e7e51fc_research.md`

## `sources/bpf-next/drivers/net/ethernet/xscale/Makefile`
- Purpose/integration: builds IXP4xx Ethernet and, conditionally before it, the IXP46x PTP clock object.
- Important symbols/config: guarded link-order block keeps `ptp_ixp46x.o` before `ixp4xx_eth.o` “to avoid deferred probing”; `ixp4xx_eth.o` always builds with `CONFIG_IXP4XX_ETH`.
- Study notes/risks: the comment matters because the Ethernet driver calls into the PTP provider via `ixp46x_ptp_find()` and otherwise falls back to `-EPROBE_DEFER`.
