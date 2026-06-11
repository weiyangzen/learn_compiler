# Research: sources/bpf-next/drivers/net/ethernet/freescale/xgmac_mdio.c

Source group: `group-002458-f3771e826872`
Grouped report: `Docs/researches/groups/group-002458-f3771e826872_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/xgmac_mdio.c`
- Purpose: platform MDIO bus driver for Freescale/NXP QorIQ 10G/XGMAC controllers, supporting Clause 22 and Clause 45 transactions.
- Important symbols/config: `struct tgec_mdio_controller` maps controller registers; `xgmac_mdio_{read,write}_{c22,c45}` handle protocol differences; `xgmac_mdio_set_mdc_freq()` derives `MDIO_STAT_CLKDIV` from the input clock and `clock-frequency`; DT/ACPI properties also control `little-endian`, `suppress-preamble`, `fsl,erratum-a009885`, and `fsl,erratum-a011043`.
- Dependencies/integration: registers an `mii_bus` via `of_mdiobus_register()` or `acpi_mdiobus_register()`, uses common PHY/MDIO core APIs, and relies on platform firmware properties for endianness and errata handling.
- Risks/study notes: wait loops are tight CPU polls with fixed `TIMEOUT` iterations and no sleep, so timeout sensitivity depends on hardware latency; erratum A009885 forces local IRQ masking around reads; A011043 changes read-error interpretation, so platform properties materially affect semantics.
