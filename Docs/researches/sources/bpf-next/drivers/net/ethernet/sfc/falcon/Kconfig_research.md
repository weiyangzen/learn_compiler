# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/Kconfig

Source group: `group-002638-db78b025c8aa`
Grouped report: `Docs/researches/groups/group-002638-db78b025c8aa_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/Kconfig`
Purpose: Kconfig entries for the Falcon-generation Solarflare driver and its optional MTD support.

Important symbols/configuration:
- `config SFC_FALCON`: tristate main driver option; depends on `PCI`, selects `MDIO`, `CRC32`, `I2C`, `I2C_ALGOBIT`.
- `config SFC_FALCON_MTD`: optional flash/EEPROM exposure as MTD devices; depends on compatible `MTD` linkage and defaults to `y`.

Dependencies:
- Kernel config dependencies show the driver needs PCI transport, MDIO management, checksum support, and bitbanged I2C infrastructure.
- MTD support is explicitly constrained to avoid invalid built-in/module combinations.

Integration role:
- Governs whether `sfc-falcon` is built and whether onboard nonvolatile storage support is compiled in.
- Selected symbols hint at hardware-management paths used elsewhere in the Falcon subtree.

Risks:
- `SFC_FALCON_MTD` exposes firmware storage to userspace; useful for updates, but a misused interface is operationally sensitive.
- Dependency expression `!(SFC_FALCON=y && MTD=m)` is important for avoiding illegal linkage states.

Study notes:
- Read together with the Falcon `Makefile` and `#ifdef CONFIG_SFC_FALCON_MTD` blocks in C headers/sources to see feature gating end to end.
