# Research: sources/bpf-next/drivers/net/dsa/microchip/ksz_common.c

Source group: `group-002368-79217ac5eda6`
Grouped report: `Docs/researches/groups/group-002368-79217ac5eda6_research.md`

## `sources/bpf-next/drivers/net/dsa/microchip/ksz_common.c`
Core DSA switch implementation for Microchip KSZ/LAN families. This file binds chip-specific ops/tables into a common runtime, handles switch detection/registration, phylink/EEE/MDIO/IRQ/PTP/DCB/WoL integration, MIB collection, STP membership updates, traffic control setup, and global chip metadata export via `ksz_switch_chips`.

Important symbols/configuration:
- `ksz_switch_chips[]`: central per-chip capability table. Encodes IDs, port counts, CPU port masks, MIB layout, XMII control encoding, regmap access tables, PTP/EEE/SGMII/MDIO support, and chip-specific `ksz_dev_ops`.
- `ksz_*_dev_ops` and `*_phylink_mac_ops`: vtable layer selecting family-specific implementations from `ksz8.h`, `ksz9477.h`, `lan937x.h`.
- Register/mask/shift arrays like `ksz8463_regs`, `ksz9477_masks`, `lan937x_shifts`: abstract family register layout differences behind indexed enums from `ksz_common.h`.
- `ksz_setup` / `ksz_teardown` / `ksz_switch_register` / `ksz_switch_remove`: probe and lifecycle path.
- `ksz_update_port_member`: recomputes hardware forwarding membership from bridge membership, STP state, isolation, HSR, and CPU-port reachability.
- `ksz_mdio_register`, `ksz_parse_dt_phy_config`, `ksz_irq_phy_setup`: build the user MDIO bus, optionally through a parent side-MDIO bus.
- `ksz_r_mib_stats64`, `ksz88xx_r_mib_stats64`, `ksz_mib_read_work`: convert raw counters into kernel link stats and schedule periodic refresh.
- `ksz_support_eee`, `ksz_set_mac_eee`: expose only hardware that is considered operational, with explicit errata exclusions.
- `ksz_switch_macaddr_get/put`, `ksz_hsr_join/leave`, `ksz_get_wol`/`ksz_set_wol`: shared switch-MAC ownership for WoL and HSR offload.

Dependencies/integration:
- Heavy dependence on DSA, phylink, ethtool, switchdev, bridge/VLAN/HSR, IRQ domain, OF/MDIO, regmap, and PTP/DCB helper files in this driver subtree.
- Calls into chip-family helpers declared in `ksz8.h`, `ksz9477.h`, `lan937x.h`, plus `ksz_dcb.h` and `ksz_ptp.h`.
- Exported APIs `ksz_switch_chips`, `ksz_switch_alloc`, `ksz_switch_register`, `ksz_switch_shutdown`, etc. are the glue used by bus frontends like SPI/I2C.

Risks:
- Capability is table-driven; a bad `ksz_chip_data` entry can mis-map registers, MIBs, IRQ counts, or interface modes across an entire variant.
- Several behaviors are shared across many chips despite hardware quirks; comments explicitly note non-contiguous port maps, errata, and inferred EEE/LPI behavior.
- Locking is split across mutexes, spinlocks, delayed work, IRQ threads, and RTNL-sensitive MAC ownership; correctness depends on call-context discipline.

Study notes:
- Read this file as the control-plane hub: first `ksz_switch_chips[]`, then lifecycle (`ksz_switch_register`/`ksz_setup`), then subsystems (MDIO, IRQ, stats, phylink, TC, WoL).
- The indexed `regs`/`masks`/`shifts` arrays are the key abstraction that lets common code span multiple switch families.
