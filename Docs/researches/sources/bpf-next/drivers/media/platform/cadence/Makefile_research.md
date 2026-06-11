# Research: sources/bpf-next/drivers/media/platform/cadence/Makefile

Source group: `group-002182-97a4394f1639`
Grouped report: `Docs/researches/groups/group-002182-97a4394f1639_research.md`

## `sources/bpf-next/drivers/media/platform/cadence/Makefile`
- Builds `cdns-csi2rx.o` under `CONFIG_VIDEO_CADENCE_CSI2RX` and `cdns-csi2tx.o` under `CONFIG_VIDEO_CADENCE_CSI2TX`.
- Integration role: direct mapping from the two Kconfig symbols to their standalone driver objects.
