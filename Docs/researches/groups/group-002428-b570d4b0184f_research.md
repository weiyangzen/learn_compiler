## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/cxgb2.c`
- Purpose: top-level Chelsio T1/T2 PCI Ethernet driver glue. It binds PCI probe/remove to per-port `net_device` creation, wires shared adapter state to Linux netdev/NAPI/ethtool, and manages card bring-up/teardown, link reporting, stats polling, and T1B clock/powersave control.
- Important symbols/configuration: module params `dflt_msg_enable`, `t1powersave`, `disable_msi`; lifecycle functions `cxgb_up()`, `cxgb_down()`, `cxgb_open()`, `cxgb_close()`; ethtool ops in `t1_ethtool_ops`; netdev ops in `cxgb_netdev_ops`; periodic MAC stats work in `mac_stats_task`; T1B clock reprogramming via `bit_bang()` and `t1_clock()`.
- Dependencies/integration: depends on MAC/PHY/SGE/TP/ESPI abstractions from `gmac.h`, `cphy.h`, `sge.h`, `tp.h`, `espi.h`, and register definitions from `regs.h`/`elmer0.h`. `init_one()` allocates one shared `struct adapter` across all ports, initializes hardware/software modules, registers ports individually, and leaves per-port MAC/PHY implementations to lower layers.
- Risks/study notes: shared adapter state means open/close/NAPI/IRQ ordering matters across ports; stats update uses delayed work plus `work_lock`/memory barriers for shutdown synchronization; `get_stats()` exposes a fixed stats string table but only appends ESPI counters when `adapter->espi` exists; T1B clocking path is hardware-specific, delay-heavy, and guarded only by `tpi_lock`.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/elmer0.h`
- Purpose: register/bitfield header for the “Elmer0” sideband device used for GPIO, interrupt muxing, and MI1 MDIO/TPI access.
- Important symbols/configuration: register bases like `A_ELMER0_INT_ENABLE`, `A_ELMER0_INT_CAUSE`, `A_ELMER0_GPO`; MI1 config/address/data/op fields (`V_MI1_*`, `F_MI1_*`); simple GPIO bit constants `ELMER0_GP_BIT0`..`ELMER0_GP_BIT19`; MI1 direct/indirect op codes.
- Dependencies/integration: consumed by the main driver, PHY drivers, and PM3393/MY3126 reset paths to toggle LEDs, lasers, reset pins, and interrupt routing through TPI reads/writes.
- Risks/study notes: this is effectively a hardware ABI file; many callers use raw magic GPIO bits, so understanding board-specific wiring requires correlating these constants with per-board code rather than this header alone.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/espi.c`
- Purpose: implements ESPI block initialization, interrupt handling, TRICN training/programming, and lightweight monitoring access for T2-era hardware.
- Important symbols/configuration: private `struct peespi`; interrupt mask `ESPI_INTR_MASK`; TRICN helpers `tricn_write()`/`tricn_init()`; board/MAC-specific setup via `espi_setup_for_pm3393()`, `_vsc7321()`, `_ixf1010()`; public entry points `t1_espi_init()`, `t1_espi_intr_*()`, `t1_espi_get_mon()`, `t1_espi_get_mon_t204()`.
- Dependencies/integration: uses `regs.h` ESPI/PL register definitions and `common.h` chip/board helpers such as `t1_is_T1B()` and `is_T2()`. The main driver reads ESPI interrupt counters for ethtool stats, and `sge.c` uses ESPI monitor reads for the T204 stuck-packet workaround.
- Risks/study notes: interrupt handling contains explicit T1B hardware-bug workarounds, including disabling ESPI interrupts entirely on T1B; monitor reads temporarily rewrite `A_ESPI_MISC_CONTROL` under a spinlock; `tricn_write()` busy-polls with a fixed attempt count and no backoff, so timeouts are only logged, not recovered.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/espi.h`
- Purpose: public ESPI interface for the cxgb driver family.
- Important symbols/configuration: `struct espi_intr_counts` defines the software-visible ESPI error/drop counters; `struct peespi` is opaque; prototypes expose create/init/destroy, interrupt control, counter retrieval, and monitor access.
- Dependencies/integration: included by the main driver and SGE code so they can treat ESPI as an attachable submodule without knowing its private layout.
- Risks/study notes: the header is intentionally thin; almost all behavior lives in `espi.c`, so this file mainly defines the stable internal ABI between submodules.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/fpga_defs.h`
- Purpose: FPGA-specific register map and bitfield definitions for alternate/non-ASIC hardware blocks such as MI0 and GMAC.
- Important symbols/configuration: FPGA interrupt causes/enables (`FPGA_PCIX_INTERRUPT_*`, `FPGA_TP_INTERRUPT_*`, `FPGA_GMAC_INTERRUPT_*`), MI0 MDIO registers/fields, and GMAC CSR/register-layout macros like `MAC_REG_CSR(idx)`.
- Dependencies/integration: serves as low-level hardware description for code paths targeting FPGA implementations rather than the ASIC register map in `regs.h`.
- Risks/study notes: it is pure register ABI with no validation or typing; many names overlap conceptually with ASIC-side definitions, so mixing `fpga_defs.h` and `regs.h` semantics would be an easy source of subtle bugs.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/gmac.h`
- Purpose: defines the generic MAC abstraction used by the driver to hide PM3393/VSC7326-specific implementations behind a common interface.
- Important symbols/configuration: `struct cmac_statistics` is the canonical stats layout surfaced to netdev/ethtool; `struct cmac_ops` defines reset/interrupt/link/MTU/rx-mode/stats/MAC-address hooks; `struct cmac` carries instance state; `struct gmac` is the factory/reset wrapper with `stats_update_period`.
- Dependencies/integration: `cxgb2.c` calls only through `cmac_ops`, and concrete MAC implementations like `pm3393.c` populate these hooks; the exported `t1_pm3393_ops` and `t1_vsc7326_ops` select implementations elsewhere.
- Risks/study notes: callers must defensively check optional ops such as `set_mtu` and `macaddress_set`; the stats field names are effectively part of user-visible ethtool behavior because `cxgb2.c` maps them directly.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/mv88e1xxx.c`
- Purpose: Marvell 88E1xxx copper PHY driver implementing reset, interrupt control, autonegotiation, advertisement, crossover/downshift tuning, loopback, and link-status queries through the `cphy` abstraction.
- Important symbols/configuration: helper MDIO bit twiddlers `mdio_set_bit()`/`mdio_clear_bit()`; interrupt mask `INTR_ENABLE_MASK`; key ops `mv88e1xxx_set_speed_duplex()`, `_autoneg_enable()`, `_advertise()`, `_get_link_status()`, `_interrupt_handler()`; exported factory `t1_mv88e1xxx_ops`.
- Dependencies/integration: relies on generic/simple MDIO helpers from `cphy.h`, board capabilities from `common.h`, and Elmer0 interrupt bits from `elmer0.h`. `mv88e1xxx_phy_create()` applies board-specific PHY tuning, enables downshift, and sets LED mode for T2.
- Risks/study notes: most MDIO read/write return values are ignored, so error propagation is weak; `wait` in reset is unused; the interrupt handler reads `MV88E1XXX_SPECIFIC_STATUS_REGISTER` but tests it with `MV88E1XXX_INTR_LINK_CHNG`, which is an interrupt-bit name rather than the status macro `V_PSSR_LINK`, so that path deserves extra scrutiny.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/mv88e1xxx.h`
- Purpose: vendor register and bit definitions for the Marvell 88E1xxx PHY family.
- Important symbols/configuration: compatibility defs for `BMCR_SPEED1000` and pause advertisement bits; register numbers like `MV88E1XXX_SPECIFIC_STATUS_REGISTER`; interrupt bits `MV88E1XXX_INTR_*`; control/status bit encoders such as `V_PSCR_MDI_XOVER_MODE()` and `G_PSSR_SPEED()`.
- Dependencies/integration: consumed entirely by `mv88e1xxx.c` to translate generic PHY operations into vendor-specific MDIO accesses.
- Risks/study notes: this header mixes generic MII concepts and vendor extensions in one namespace; most fields are raw macros, so correctness depends on careful pairing of register type and field family.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/mv88x201x.c`
- Purpose: Marvell 88x201x 10Gb PHY driver for XFP-class links, with LASI interrupt handling, LED control, XFP clock enable, and board-level reset/laser sequencing.
- Important symbols/configuration: `MV88x2010_LINK_STATUS_BUGS` gates required double-read clearing; LED helpers `led_init()`/`led_link()`; interrupt ops `mv88x201x_interrupt_*()`; link query `mv88x201x_get_link_status()` hardcodes 10G/full/pause; exported `t1_mv88x201x_ops`.
- Dependencies/integration: uses clause-45 MDIO helpers from `cphy.h` and Elmer0 GPIO/interrupt bits from `elmer0.h`. `mv88x201x_phy_create()` enables the XFP clock and clears sticky link state before registration.
- Risks/study notes: reset and loopback stubs do nothing at the per-port level; several MMD accesses use hardcoded vendor addresses; the driver assumes any enabled interrupt implies link-change handling and does not expose richer PHY fault detail.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/my3126.c`
- Purpose: MY3126 10Gb PHY driver that emulates link/activity interrupt behavior with delayed-work polling and drives board LEDs through Elmer0 GPIO.
- Important symbols/configuration: polling is started/stopped by `my3126_interrupt_enable()`/`_disable()` using `cphy->phy_update`; `my3126_interrupt_handler()` checks PMA/PMD link status, snapshots SUNI MSTAT counters, and toggles activity LEDs via different GPO bits on T2 vs T1B; exported `t1_my3126_ops`.
- Dependencies/integration: depends on clause-45 MDIO access from `cphy.h`, Elmer0 GPIO control, and `suni1x10gexp_regs.h` counter offsets; `my3126_poll()` simply reuses the interrupt handler from workqueue context.
- Risks/study notes: this is effectively a polling driver disguised behind interrupt hooks; it returns `cphy_cause_link_change` on every poll even when only activity LED state changed; several board behaviors are encoded as hardcoded GPIO bits and magic counter selections.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/pm3393.c`
- Purpose: PM3393 10Gb MAC implementation behind the generic `cmac` API, including reset, interrupt control, RX/TX enable/disable, MTU/rx-mode updates, flow control, MAC address programming, and RMON statistic collection.
- Important symbols/configuration: `struct _cmac_instance` stores enable/fc/mac state; `pm3393_enable_port()` clears stats and kicks link management; `pm3393_set_rx_mode()` programs promiscuous/multicast hash filters using `ether_crc`; `pm3393_update_statistics()` reconstructs counters from SUNI register triplets plus rollover bits; `pm3393_mac_create()` performs a large board bring-up script of TPI writes; exported `t1_pm3393_ops` sets `stats_update_period` to 15 minutes.
- Dependencies/integration: uses TPI accessors from `common.h`, register offsets from `suni1x10gexp_regs.h`, Elmer0 interrupt routing, and the `gmac.h` abstraction consumed by `cxgb2.c`. It is the visible MAC layer for 10Gb PM3393-backed boards.
- Risks/study notes: `pm3393_mac_create()` contains many magic/“undocumented” writes, so it is board-programming rather than self-documenting logic; global interrupts are intentionally disabled despite block masks because of unexplained assertion behavior; counter rollover handling is manual and assumes the snapshot/clear sequence is correct; reset returns `0`/`1` rather than standard errno-style negatives.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/regs.h`
- Purpose: central ASIC register map and bitfield macro library for SGE, memory controllers, TPI, TP, RAT, CSPI/ESPI, ULP, PL, MC5, and PCI config blocks.
- Important symbols/configuration: address macros `A_*`, field encoders/decoders `S_*`, `M_*`, `V_*`, `G_*`, and one-bit flags `F_*`; this file supplies virtually every MMIO constant used by `cxgb2.c`, `sge.c`, `espi.c`, and related hardware modules.
- Dependencies/integration: it is the shared low-level ABI for all cxgb hardware-facing code in this subset, especially direct `readl()`/`writel()` call sites.
- Risks/study notes: the file is dense and macro-heavy with many similarly named fields across blocks; there is no type separation between register families, so accidental cross-use is possible and hard to detect.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/sge.c`
- Purpose: implements the Scatter/Gather Engine DMA path: TX command rings, RX free lists, response queue processing, NAPI/IRQ handling, coalescing, VLAN extraction, per-port statistics, T204 transmit scheduling, and ESPI stuck-packet workarounds.
- Important symbols/configuration: core state structs `cmdQ`, `freelQ`, `respQ`, `sched`, and `sge`; exported lifecycle/control functions `t1_sge_create()`, `t1_sge_configure()`, `t1_sge_start()`, `t1_sge_stop()`, `t1_sge_destroy()`, `t1_vlan_mode()`, `t1_start_xmit()`, `t1_poll()`, `t1_interrupt()`/`t1_interrupt_thread()`; tunable `copybreak`; TX descriptor logic handles oversized page fragments via `compute_large_page_tx_descs()` and `write_large_page_tx_descs()`.
- Dependencies/integration: consumes CPL header layouts from `cpl5_cmd.h`, register macros from `regs.h`, ESPI monitor hooks from `espi.h`, and adapter/port definitions from `common.h`. The netdev layer calls into `t1_start_xmit()` and NAPI, while `cxgb2.c` delegates interrupt, ringparam, and coalescing control here.
- Risks/study notes: correctness depends on careful interaction between locks, generation bits, doorbells, NAPI, and response credits; DMA map failures are not checked; unexpected offload packets are only logged/recycled; the T204 workaround retains and mutates a cached ARP skb for retransmission; `tx_sched_stop()` appears to purge `s->p[s->port].skbq` inside a loop instead of `s->p[i].skbq`, which looks like a visible cleanup bug.
