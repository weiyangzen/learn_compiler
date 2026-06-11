# Research: sources/bpf-next/drivers/net/dsa/microchip/lan937x_main.c

Source group: `group-002369-0498a7fdb3b4`
Grouped report: `Docs/researches/groups/group-002369-0498a7fdb3b4_research.md`

## `sources/bpf-next/drivers/net/dsa/microchip/lan937x_main.c`
- Purpose: core LAN937x DSA switch logic for Microchip variants LAN9370/71/72/73/74. It handles PHY address mapping, indirect internal PHY access, switch reset/setup, CPU-port setup, MTU/ageing configuration, and RGMII delay tuning.
- Important symbols: variant-specific `lan937{0..4}_phy_addr[]` tables; `lan937x_create_phy_addr_map()` derives internal PHY addresses from chip ID plus strap-controlled offset; `lan937x_mdio_bus_preinit()` selects SPI-indirect vs side-MDIO PHY access; `lan937x_internal_phy_{read,write}()` perform VPHY indirect register cycles via `REG_VPHY_IND_*`; `lan937x_setup()` applies global MAC/backoff/MIB/clock/VPHY configuration.
- Dependencies: Linux DSA/phylink helpers, regmap-backed `ksz_*` accessors from `ksz_common.h` / `ksz9477.h`, and register definitions from `lan937x_reg.h`. It relies heavily on fields inside `struct ksz_device` and `dev->info`.
- Integration role: variant-generic implementation layer under the LAN937x family, exporting helpers used by the broader KSZ/Microchip DSA stack for setup, PHY access, phylink capability reporting, CPU port bring-up, and traffic control (`lan937x_tc_cbs_set_cinc`).
- Risks: `lan937x_internal_phy_read()` returns `0xffff` directly for non-existent PHYs despite taking `u16 *val`, which is a nonstandard error/data convention; `lan937x_set_tune_adj()` ignores return values from `ksz_pread16/pwrite16`; `lan937x_teardown()` is empty; function-local `static const u8 *phy_addr_map` is unnecessary shared state.
- Study notes: trace the setup path in order: `*_switch_init` -> `*_setup` -> `lan937x_config_cpu_port()` -> per-port `lan937x_port_setup()`. The PHY mapping logic is strap-sensitive and variant-sensitive, so it is one of the main correctness points.
