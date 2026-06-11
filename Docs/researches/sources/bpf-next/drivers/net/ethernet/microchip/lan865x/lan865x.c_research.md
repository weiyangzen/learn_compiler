# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan865x/lan865x.c

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan865x/lan865x.c`
- Purpose and symbols: SPI netdev driver for LAN865x using `oa_tc6`; handles MAC address programming, multicast hash filter setup, simple open/close TX enablement, ethtool link settings via PHY helpers, probe/remove, DT/SPI IDs, and chip-specific init such as TSU timer increment and zero-align receive frame enable.
- Integration, risks, study notes: depends heavily on OA-TC6 register and data-path helpers and the generic PHY/netdev stack. The multicast path is deferred via workqueue (`multicast_work`). Visible concerns: no explicit PHY hookup is shown in this file, MAC address change path is careful about partial register-write rollback, and probe bakes in board-note/errata behavior from comments rather than a runtime capability check.
