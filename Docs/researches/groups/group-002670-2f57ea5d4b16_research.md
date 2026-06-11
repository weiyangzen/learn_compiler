## `sources/bpf-next/drivers/net/ethernet/ti/netcp_ethss.c`
- Purpose: main TI Keystone NETCP Ethernet subsystem driver for multiple switch/port variants: 1G GBE v1.4, GBE NU/2U, and 10G XGBE. It owns probe/open/close/attach/remove, per-port link handling, ALE/VLAN/address programming, ethtool stats, and optional CPTS timestamp plumbing.
- Important symbols: variant ID/offset macros (`IS_SS_ID_*`, `GBE13_*`, `GBENU_*`, `XGBE10_*`); register-layout structs for each hardware generation; runtime state in `struct gbe_priv`, `struct gbe_slave`, `struct gbe_intf`; large `*_et_stats[]` tables that map ethtool strings to MMIO counter offsets; `keystone_ethtool_ops`; NETCP module descriptors `gbe_module` and `xgbe_module`.
- Dependencies/config: tightly coupled to `netcp.h` module APIs, `cpsw_ale` for switch table management, `cpts` for hardware timestamping, and sibling helpers `netcp_sgmii_*` / `netcp_xgbe_serdes_init`. Device tree properties used in visible code include `tx-channel`, `tx-queue`, `enable-ale`, `slave-port`, `link-interface`, `phy-handle`, `secondary-slave-ports`, and optional `cpts`.
- Integration role: maps subsystem/switch/serdes MMIO resources, sizes per-variant stats arrays, creates the ALE and CPTS instances, opens a shared TX pipe, attaches per-netdev slave ports, and maintains a periodic timer for link polling plus stats accumulation.
- Risks: variant-specific register offset setup is manual and easy to break; stats on v1.4 depend on switching visible counter banks before reads; reset/config paths use polling and raw MMIO sequencing with little failure reporting; secondary-port PHY hookup has suspicious control flow because the early `mac_phy_link` gate only tracks SGMII/XGMII while the later attach loop also handles RGMII, and the selected `phy_mode` is derived from the last iterated `slave`.
- Study notes: follow the lifecycle `gbe_probe` -> `set_*_priv` -> `gbe_attach` -> `gbe_open` -> timer/ethtool hooks, then study how `init_slave()` populates per-variant register offsets to make the generic `GBE_REG_ADDR()` macro work.

## `sources/bpf-next/drivers/net/ethernet/ti/netcp_sgmii.c`
- Purpose: small SGMII control helper for reset, runtime reset, link-read, and mode programming.
- Important symbols: port-to-register mapping macros (`SGMII_OFFSET`, `SGMII_*_REG`), low-level accessors, and exported helpers `netcp_sgmii_reset`, `netcp_sgmii_rtreset`, `netcp_sgmii_get_port_link`, `netcp_sgmii_config`.
- Dependencies/config: depends on `netcp.h` for link-interface constants such as `SGMII_LINK_MAC_PHY` and on MMIO primitives. Callers in `netcp_ethss.c` pass the correct per-port SGMII base.
- Integration role: abstracts the SGMII block so the main ETHSS driver can configure ports without duplicating register programming logic.
- Risks: `netcp_sgmii_reset()` busy-waits forever with no timeout; `netcp_sgmii_config()` logs PLL/link failures but still returns `0`; configuration values are magic constants tied to undocumented hardware modes.
- Study notes: the key thing to verify against hardware docs is how interface enum values map onto `mr_adv_ability` and `control`, and why ports 2/3 use a separate offset formula.

## `sources/bpf-next/drivers/net/ethernet/ti/netcp_xgbepcsr.c`
- Purpose: 10G XGBE serdes/PCS-R bring-up code with hardcoded register sequences, PLL lock polling, lane enablement, and limited recovery logic.
- Important symbols: `struct serdes_cfg` plus the large `cfg_*` tables, `netcp_xgbe_serdes_init()`, `netcp_xgbe_serdes_config()`, lane helpers, and the small link-state machine in `netcp_xgbe_check_link_status()`.
- Dependencies/config: depends on `netcp.h` and is called from `netcp_ethss.c` during XGBE probe after MMIO mapping. It also touches XGBE switch registers (`XGBE_CTRL_OFFSET`, `XGBE_SGMII_*_OFFSET`) and serdes registers directly.
- Integration role: this is the hardware-specific serdes bootstrap layer below the generic XGBE NETCP driver; without it, the main driver cannot establish PCS/XGMII link readiness.
- Risks: configuration is almost entirely magic-number programming; comments admit some settings are board-specific (“EVM + RTM-BOC specific”); `PHY_A(serdes)` is hardwired to `0`, so only one TBUS access path is live; `netcp_xgbe_serdes_check_lane()` return value is ignored by `netcp_xgbe_serdes_config()`, so lane-training failure does not propagate.
- Study notes: read this as a sequencer, not a reusable abstraction. The useful map is reset -> CMU config -> lane config -> common enable -> PLL enable -> lock wait -> XGMII enable -> lane check.

## `sources/bpf-next/drivers/net/ethernet/ti/tlan.c`
- Purpose: legacy TI ThunderLAN PCI/EISA Ethernet driver covering probe, netdev operations, interrupt-driven TX/RX rings, PHY management via manual MII bit-banging, EEPROM reads, and link/activity timers.
- Important symbols: module params `aui[]`, `duplex[]`, `speed[]`, `debug`; board tables and PCI IDs; netdev ops/ethtool ops; interrupt dispatch table `tlan_int_vector`; DMA ring helpers around `struct tlan_list`; PHY state machine (`tlan_phy_*`); EEPROM helpers (`tlan_ee_*`).
- Dependencies/config: uses `tlan.h` for the hardware ABI, plus PCI, optional EISA, DMA API, MII helpers, timers, workqueues, and classic `dev->stats`. EISA support is compiled into the same driver rather than split.
- Integration role: owns the full device lifecycle from bus probe through reset, link establishment, RX/TX DMA list management, ioctl/EEPROM exposure, and suspend/resume.
- Risks: the visible EISA path appears unsafe because `tlan_init()` and several cleanup/error paths dereference `priv->pci_dev->dev` even when `pdev == NULL`; DMA mapping calls are unchecked; much of the logic relies on legacy timer manipulation and manual ring bookkeeping; PHY and EEPROM access are serialized by ad hoc spinlock/MII bit-banging rather than phylib or i2c abstractions.
- Study notes: the driver is easiest to understand in layers: probe/init allocates coherent ring storage and MAC address, `tlan_open()`/`tlan_start()` reset hardware and start link negotiation, interrupts drain/advance descriptor lists, and timer callbacks drive PHY transitions plus LED behavior.

## `sources/bpf-next/drivers/net/ethernet/ti/tlan.h`
- Purpose: shared ThunderLAN ABI/header defining register offsets, descriptor formats, private driver state, timer IDs, EEPROM/MII constants, and small inline I/O/hash helpers.
- Important symbols: `struct tlan_buffer`, `struct tlan_list`, `struct tlan_priv`; host/DIO register definitions; interrupt codes and descriptor status bits; PHY register bitfields; inline DIO accessors and `tlan_hash_func()`.
- Dependencies/config: includes `linux/io.h`, `linux/types.h`, and `linux/netdevice.h`; meant to be consumed directly by `tlan.c` and tightly mirrors the hardware programming model.
- Integration role: provides the binary-contract layer for the ThunderLAN driver: descriptor layout, MMIO/I/O-port register numbers, and the meaning of status/control bits used throughout `tlan.c`.
- Risks: nearly everything is hardcoded to I/O-port access and legacy register semantics; the private struct embeds board-specific assumptions and timer state; helper macros like `CIRC_INC` and raw bit I/O wrappers are terse and easy to misuse.
- Study notes: separate “host registers” from “internal DIO registers” first, then map how the ring descriptor bits (`TLAN_CSTAT_*`) and PHY/MII constants feed the code paths in `tlan.c`.

## `sources/bpf-next/drivers/net/ethernet/toshiba/Kconfig`
- Purpose: Kconfig menu for Toshiba Ethernet drivers.
- Important symbols/config: `NET_VENDOR_TOSHIBA` gates the submenu; `GELIC_NET` builds the PS3 Ethernet driver and selects `PS3_SYS_MANAGER`; `GELIC_WIRELESS` is an optional bool layered on top of `GELIC_NET && WLAN`; `TC35815` enables the Toshiba TC35815 driver and selects `PHYLIB`.
- Dependencies: vendor menu depends on `PCI && MIPS || PPC_PS3`, which parses as `(PCI && MIPS) || PPC_PS3`; driver entries then add their own narrower dependencies.
- Integration role: supplies the config symbols consumed by the Toshiba `Makefile`.
- Risks: dependency precedence matters here; as written, `NET_VENDOR_TOSHIBA` can appear on `PPC_PS3` even without `PCI`, which may be intentional but is worth remembering when reading menu visibility.
- Study notes: `GELIC_WIRELESS` is not its own module choice; it only controls whether extra wireless objects are linked into the PS3 gelic driver.

## `sources/bpf-next/drivers/net/ethernet/toshiba/Makefile`
- Purpose: build rules for Toshiba Ethernet drivers.
- Important symbols/config: `obj-$(CONFIG_GELIC_NET) += ps3_gelic.o`; `gelic_wireless-$(CONFIG_GELIC_WIRELESS) += ps3_gelic_wireless.o`; `ps3_gelic-objs += ps3_gelic_net.o $(gelic_wireless-y)`; `obj-$(CONFIG_TC35815) += tc35815.o`.
- Dependencies: driven directly by the Kconfig symbols above.
- Integration role: builds `ps3_gelic.o` as a composite object with optional wireless support compiled in, and builds `tc35815.o` independently.
- Risks: no major logic risk, but wireless support is link-time composition inside `ps3_gelic.o`, so studying runtime behavior requires remembering it is not a separate module boundary.
- Study notes: this Makefile is a compact map from config symbols to object topology; it is useful mainly for understanding that GELIC wireless code is conditionally folded into the main PS3 driver.
