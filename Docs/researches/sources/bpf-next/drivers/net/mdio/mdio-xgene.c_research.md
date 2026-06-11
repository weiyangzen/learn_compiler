# Research: sources/bpf-next/drivers/net/mdio/mdio-xgene.c

Source group: `group-002689-d345d0468d85`
Grouped report: `Docs/researches/groups/group-002689-d345d0468d85_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-xgene.c`
- Purpose: APM X-Gene MDIO driver supporting two hardware modes: RGMII MDIO via MAC management registers and XFI MDIO via dedicated MDIO CSR space. Also exposes several helpers to other code via `EXPORT_SYMBOL`.
- Important symbols: `xgene_mdio_rd_mac()` / `xgene_mdio_wr_mac()` serialize MAC CSR commands with `mac_lock`; `xgene_mdio_rgmii_read/write()` implement clause 22 access through management registers; `xgene_xfi_mdio_read/write()` operate directly on XFI MDIO CSRs; `xgene_mdio_reset()` handles OF clock reset vs ACPI `_RST`, ECC init, and GMAC reset; `xgene_mdio_probe()` selects mode from match data and registers the bus; `xgene_enet_phy_register()` plus `acpi_register_phy()` support ACPI-discovered PHYs.
- Dependencies: platform bus, OF/ACPI match tables, clock framework, MMIO read/write, MDIO/PHY core, X-Gene register constants and `struct xgene_mdio_pdata` from `<linux/mdio/mdio-xgene.h>`.
- Integration role: supplies the low-level MDIO transport for X-Gene Ethernet hardware and supports both DT and ACPI boot flows, including manual ACPI PHY registration when bus auto-probing is masked off.
- Risks: XFI write path ignores timeout failure and always returns `0`; several helpers print global `pr_err` rather than device-scoped errors; cleanup differs between OF and ACPI; `mdiobus_alloc()` is unmanaged, so error paths depend on explicit `mdiobus_free()`.
- Study notes: distinguish the two `bus->priv` conventions in probe: RGMII stores `pdata`, XFI stores the MDIO CSR base directly. The reset sequence is hardware-specific and worth tracing first when debugging probe failures.
