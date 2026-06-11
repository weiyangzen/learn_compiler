# Research: sources/bpf-next/drivers/net/phy/mscc/mscc_main.c

Source group: `group-002698-56595c8780e7`
Grouped report: `Docs/researches/groups/group-002698-56595c8780e7_research.md`

## `sources/bpf-next/drivers/net/phy/mscc/mscc_main.c`
- Purpose: main VSC85xx PHY driver entrypoint. It provides common phylib hooks, probe/init logic for multiple chip variants, firmware patching of the embedded 8051, package-level shared setup, CSR/TR access helpers, WOL/LED/downshift/MDIX support, and registration of the `phy_driver` table.
- Important symbols: `vsc85xx_probe_common()` builds per-device private state from `vsc85xx_probe_config`; `vsc8584_config_init()` and `vsc8514_config_init()` are the package-aware bring-up paths; `phy_base_read/write()` and `vsc85xx_csr_read/write()` are the core package/CSR access primitives; `vsc8584_config_pre_init()` and `vsc8574_config_pre_init()` contain the large firmware/analog tuning sequences; `vsc8584_get_base_addr()` derives package base addresses for shared resources.
- Dependencies: phylib, firmware loader, DT for LED/edge-rate parsing, shared register definitions in `mscc.h`, SerDes support in `mscc_serdes.c`, MACsec in `mscc_macsec.c`, and PTP in `mscc_ptp.c`. Firmware names are surfaced via `MODULE_FIRMWARE`.
- Integration role: this file stitches the subsystem together. It decides which variant gets MACsec/PTP/package support, initializes shared package resources once, then attaches per-PHY runtime hooks such as interrupts, timestamping, MACsec, stats, and LED control.
- Risks: lock discipline is critical and mixed between `phydev->lock`, `mdio_lock`, and package-wide sequencing; many init arrays are opaque silicon-tuning tables with no semantic validation; several paths rely on `phy_package_init_once()`/`phy_package_probe_once()` ordering; failed mid-sequence firmware/SerDes operations can leave hardware in partially configured state.
- Study notes: read in this order for comprehension: `vsc85xx_probe_common()` -> `vsc8584_get_base_addr()` -> `vsc8584_config_init()` / `vsc8514_config_init()` -> CSR helpers -> firmware patch helpers -> `vsc85xx_driver[]`. The driver table is also the definitive map of which chips use the advanced package/MACsec/PTP path.
