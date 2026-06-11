# Research: sources/bpf-next/drivers/staging/axis-fifo/Kconfig

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/axis-fifo/Kconfig`
Defines `CONFIG_XIL_AXIS_FIFO` as a tristate platform driver for the Xilinx AXI-Stream FIFO IP, gated by `OF && HAS_IOMEM`. It exposes the driver to device-tree based systems and documents the non-DMA Ethernet use case. No runtime logic; the important interface is the config symbol itself.
