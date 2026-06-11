# Research: sources/bpf-next/drivers/net/ethernet/stmicro/Kconfig

Source group: `group-002652-8120a4ad1868`
Grouped report: `Docs/researches/groups/group-002652-8120a4ad1868_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/Kconfig`
Purpose: top-level vendor menu for STMicroelectronics/Synopsys-based Ethernet drivers. Important configuration: `NET_VENDOR_STMICRO` depends on `HAS_IOMEM` and sources `drivers/net/ethernet/stmicro/stmmac/Kconfig` when enabled. Integration role: purely a menu gate; the real driver matrix lives under `stmmac/`. Study note: help text frames this as STMicro, but the subtree clearly hosts many Synopsys DWMAC glue layers for non-ST vendors too.
