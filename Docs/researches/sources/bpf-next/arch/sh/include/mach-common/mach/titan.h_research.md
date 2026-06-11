# Research: sources/bpf-next/arch/sh/include/mach-common/mach/titan.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/mach-common/mach/titan.h`
Titan board I/O prefix plus four `evt2irq()`-derived interrupt assignments for WAN/LAN/mPCI/USB. Note that `TITAN_IRQ_MPCIB` and `TITAN_IRQ_USB` share the same event code here, which is an immediate study point for demuxing or mutually exclusive hardware use.
