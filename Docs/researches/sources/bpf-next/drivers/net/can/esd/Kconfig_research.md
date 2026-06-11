# Research: sources/bpf-next/drivers/net/can/esd/Kconfig

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/esd/Kconfig`
Single Kconfig entry for the esd electronics CAN-PCI(e)/402 family driver. It depends on `PCI && HAS_DMA`, reflecting the board’s MMIO + DMA design, and builds as `esd_402_pci`. Integration role is only build-time enablement. Study note: the help text frames the supported form factors but not protocol features.
