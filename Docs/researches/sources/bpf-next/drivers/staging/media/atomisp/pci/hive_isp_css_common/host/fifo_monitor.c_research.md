# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/fifo_monitor.c

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/fifo_monitor.c`
Large host-side decoder from stream-monitor registers to logical channel state, plus tri-state FIFO switch inspection. It depends on `gp_device`, `hive_isp_css_defs.h` port IDs, and raw device reads; study it as a hand-maintained routing table, with high regression risk from manual port mapping and a few asymmetric channels that have no monitor on one side.
