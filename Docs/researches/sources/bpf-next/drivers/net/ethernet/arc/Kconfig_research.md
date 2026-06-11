# Research: sources/bpf-next/drivers/net/ethernet/arc/Kconfig

Source group: `group-002394-7bc895729dee`
Grouped report: `Docs/researches/groups/group-002394-7bc895729dee_research.md`

## `sources/bpf-next/drivers/net/ethernet/arc/Kconfig`
Purpose/symbols: Kconfig for ARC Ethernet support, defining `NET_VENDOR_ARC`, hidden `ARC_EMAC_CORE`, and user-facing `EMAC_ROCKCHIP`.
Dependencies/integration: Ties the ARC EMAC core to architecture/build dependencies and selects `MII`, `PHYLIB`, and `CRC32`; `EMAC_ROCKCHIP` pulls in the common core.
Risks/study notes: Configuration is simple; the key detail is that the common driver is reusable beyond ARC via `ARCH_ROCKCHIP` and `COMPILE_TEST`.
