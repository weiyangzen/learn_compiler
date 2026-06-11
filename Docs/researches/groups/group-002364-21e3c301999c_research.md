## `sources/bpf-next/drivers/net/can/xilinx_can.c`
- Purpose: platform `net_device` driver for Xilinx AXI CAN, CAN FD, CANPS, and CANFD PS controllers. It bridges MMIO CAN IP blocks to SocketCAN, NAPI, ethtool stats, runtime PM, reset, and optional PHY transceiver power control.
- Important symbols: `struct xcan_priv` stores CAN core state, register accessors, clocks, reset, ECC counters, and TX queue accounting; `struct xcan_devtype_data` selects per-IP capabilities via flags like `XCAN_FLAG_TX_MAILBOXES`, `XCAN_FLAG_RX_FIFO_MULTI`, `XCAN_FLAG_CANFD_2`. Register/bit definitions cover classic CAN, CAN FD, ECC, and FIFO/mailbox variants.
- Core flow: `xcan_probe()` resolves DT match data and FIFO depths, allocates a CAN netdev, wires clocks/reset/PM, detects register endianness, sets up NAPI, and registers the candev. `xcan_open()/xcan_close()` manage transceiver power, runtime PM, IRQs, reset/start, and queue lifecycle.
- Data path: `xcan_start_xmit_*()` selects FIFO vs mailbox transmit, `xcan_write_frame()` encodes SocketCAN IDs/DLC/data into hardware layout, RX is split between `xcan_rx()` and `xcanfd_rx()`, and `xcan_rx_poll()` drains hardware FIFO under NAPI. Error/state handling is centralized in `xcan_err_interrupt()`, `xcan_state_interrupt()`, and error-state helpers.
- Dependencies/integration: Linux CAN core (`can_priv`, `open_candev`, `can_change_state`, echo SKBs), platform/OF, clk/reset/PHY/PM frameworks, ethtool, and NAPI. OF compatibles pick `xcan_*_data`, and DT properties such as `tx-fifo-depth`, `tx-mailbox-count`, `rx-fifo-depth`, and `xlnx,has-ecc` materially affect behavior.
- Risks/study notes: TX completion accounting is subtle and relies on `TXOK` plus optional `TXFEMP` synchronization to infer how many frames left hardware; that is the main correctness hotspot. FIFO/mailbox mode, CAN FD 1.0 vs 2.0 timing/TDC fields, and endianness switching in probe are worth tracing first. ECC counters intentionally accept a small read/reset race.

## `sources/bpf-next/drivers/net/dsa/Kconfig`
- Purpose: top-level Kconfig menu for DSA switch drivers under `drivers/net/dsa`.
- Important configuration: gates all entries on `NET_DSA`, includes subdirectories via `source`, and defines per-driver symbols such as `NET_DSA_BCM_SF2`, `NET_DSA_MT7530*`, `NET_DSA_MV88E6060`, `NET_DSA_SMSC_LAN9303*`, `NET_DSA_VITESSE_VSC73XX*`, and others.
- Dependencies/integration: many symbols `select` tag drivers, PHY helpers, regmap, MDIO helpers, or imply transport-specific backends. This file is the integration point connecting the DSA core menu to vendor-specific Kconfig fragments like `b53/Kconfig`.
- Risks/study notes: `select` vs `imply` is significant here; e.g. `NET_DSA_MT7530` implies but does not force MDIO/MMIO backends. Transport split symbols (`*_I2C`, `*_MDIO`, `*_SPI`, `*_PLATFORM`) are important for understanding which compilation units become reachable.

## `sources/bpf-next/drivers/net/dsa/Makefile`
- Purpose: build map for DSA drivers and subdirectories.
- Important symbols: each `obj-$(CONFIG_...)` line ties Kconfig symbols to concrete objects, including composite objects like `bcm-sf2-objs := bcm_sf2.o bcm_sf2_cfp.o`.
- Dependencies/integration: `obj-y += b53/` and other subdirs mean the vendor subtree Makefiles decide which transport/common pieces build once the directory is entered. The file mirrors the top-level DSA Kconfig structure.
- Risks/study notes: watch the split between common core objects and transport wrappers; for B53, `b53_common.o` is built by `CONFIG_B53`, while MDIO/SPI/MMAP/SRAB backends are separate symbols.

## `sources/bpf-next/drivers/net/dsa/b53/Kconfig`
- Purpose: configuration entry point for Broadcom BCM53xx/B53 switch support and its bus-specific frontends.
- Important configuration: `menuconfig B53` enables the shared library and selects several Broadcom DSA tag formats. Backend symbols are `B53_SPI_DRIVER`, `B53_MDIO_DRIVER`, `B53_MMAP_DRIVER`, `B53_SRAB_DRIVER`, and optional `B53_SERDES`.
- Dependencies/integration: backends depend on `B53` plus bus capabilities like `SPI` or `HAS_IOMEM`; some have platform defaults (`BCM63XX`, `ARCH_BCM_IPROC`, `ARCH_BCM_NSP`). `B53_SRAB_DRIVER` also has an explicit dependency expression referencing `B53_SERDES`.
- Risks/study notes: `B53` is a reusable switch-library core, not a single transport driver. Tag protocol selection happens at core enable time, while actual register access is deferred to transport-specific modules.

## `sources/bpf-next/drivers/net/dsa/b53/Makefile`
- Purpose: build map for the B53 subtree.
- Important symbols: `b53_common.o` is the always-on shared implementation behind `CONFIG_B53`; transport backends (`b53_spi.o`, `b53_mdio.o`, `b53_mmap.o`, `b53_srab.o`) and `b53_serdes.o` are optional.
- Dependencies/integration: reflects the Kconfig split between common switch logic and concrete register-access methods.
- Risks/study notes: if behavior differs by bus, check backend `b53_io_ops`; if behavior differs by chip family, check `b53_common.c` and `b53_priv.h`.

## `sources/bpf-next/drivers/net/dsa/b53/b53_common.c`
- Purpose: main B53 switch library implementing DSA switch operations, chip-family dispatch, VLAN/FDB/MDB handling, phylink hooks, ethtool stats, EEE, mirroring, and reset/setup logic.
- Important symbols: MIB descriptor tables (`b53_mibs*`), `b53_switch_ops`, `b53_phylink_mac_ops`, chip descriptors in `b53_switch_chips[]`, and many helpers around VLAN table access (`b53_set/get_vlan_entry`), ARL/FDB (`b53_arl_*`), port state, and phylink MAC configuration. `b53_switch_alloc()`, `b53_switch_detect()`, and `b53_switch_register()` form the public lifecycle API used by transport drivers.
- Dependencies/integration: consumes low-level `b53_io_ops` from transport backends, register definitions from `b53_regs.h`, device metadata from `b53_priv.h`, and plugs into DSA, phylink, devlink, ethtool, PHYLIB, and bridge/switchdev APIs. Exported symbols allow other B53 transport drivers and helpers to share the core logic.
- Integration role: this is the functional center of the B53 stack. Transport files only provide register access and bus probing; virtually all switch behavior, hardware quirks, and DSA policy live here.
- Risks: heavy chip-specific branching (`is5325`, `is63xx`, `is58xx`, etc.) means behavior can diverge sharply across SKUs. CPU-port numbering quirks (port 5 vs 8), global VLAN filtering semantics, ARL/VLAN polling timeouts, and mixed multicast/unicast ARL semantics are the main correctness hotspots.
- Study notes: start with `b53_setup()`, `b53_apply_config()`, and `b53_switch_init()` for initialization, then follow `b53_switch_ops` entry points by feature area. The `b53_chip_data` table is the quickest map from chip ID to VLAN/ARL/Jumbo/register-layout behavior.

## `sources/bpf-next/drivers/net/dsa/b53/b53_mdio.c`
- Purpose: MDIO-backed B53 transport driver plus MDIO register-access implementation.
- Important symbols: `b53_mdio_op()` performs pseudo-PHY page/reg command sequencing through `REG_MII_PAGE`, `REG_MII_ADDR`, and `REG_MII_DATA*`; `b53_mdio_ops` exposes typed read/write callbacks for the common core. `b53_mdio_probe()` validates Broadcom OUIs, allocates a `b53_device`, and registers the switch.
- Dependencies/integration: uses `mdiobus_*_nested()` on Broadcom pseudo-PHY address `BRCM_PSEUDO_PHY_ADDR`, ties into the MDIO device model via `mdio_module_driver`, and hands the resulting `b53_io_ops` to `b53_switch_alloc()/register()`.
- Risks/study notes: page caching via `dev->current_page` is stateful and bus-shared correctness depends on the core mutex wrappers. There is a special `bcm7445d0` deferral path to avoid probing from the wrong MDIO controller. Note the split between `dev->priv` and `dev->bus`; switch register access uses `priv`, PHY register writes use `dev->bus`.

## `sources/bpf-next/drivers/net/dsa/b53/b53_mmap.c`
- Purpose: MMIO-backed B53 transport driver, mainly for BCM63xx-style integrated switches.
- Important symbols: `b53_mmap_read*/write*()` map B53 page/register space directly onto memory, with optional big-endian access via platform data. `struct b53_mmap_priv` also tracks syscon/regmap-based PHY power control state.
- Dependencies/integration: integrates with platform devices, OF resource mapping, `syscon`/`regmap` for EPHY/GPHY enable bits, and passes `b53_mmap_ops` to the shared core. `b53_mmap_probe_of()` synthesizes `b53_platform_data` from DT, including enabled port bitmap from `ports` child nodes.
- Risks/study notes: PHY accessors intentionally return `-EIO`; this backend is about switch register access plus out-of-band PHY power gating, not direct MDIO reads. Endianness and odd-alignment checks matter here because different register widths are read directly from mapped memory.

## `sources/bpf-next/drivers/net/dsa/b53/b53_priv.h`
- Purpose: private B53 shared header defining transport ops, device state, ARL entry encoding helpers, chip/variant predicates, and exported core APIs.
- Important symbols: `struct b53_io_ops`, `struct b53_device`, `struct b53_port`, `struct b53_vlan`, `struct b53_arl_ops`, and chip ID constants. The `b53_build_op` macro generates mutex-protected typed register wrappers around backend ops.
- Dependencies/integration: this is the contract between `b53_common.c` and all transport drivers. It also exposes shared helpers for SerDes, reset GPIO lookup, and exported DSA feature hooks.
- Risks/study notes: `is5365()` is compile-time gated by `CONFIG_BCM47XX`, which means some chip-family behavior disappears outside that config. The ARL conversion helpers encode multiple chip-specific layouts; bugs here would corrupt FDB/MDB behavior across all backends.

## `sources/bpf-next/drivers/net/dsa/b53/b53_regs.h`
- Purpose: register and bitfield map for B53 switch cores.
- Important symbols: page selectors (`B53_CTRL_PAGE`, `B53_VLAN_PAGE`, `B53_ARLIO_PAGE`, etc.), control/status bits, ARL/VLAN/Jumbo/EAP/EEE register definitions, and chip-specific format variants such as `*_25`, `*_63XX`, `*_89`.
- Dependencies/integration: consumed everywhere in the B53 stack, especially `b53_common.c` and the bus backends. It effectively defines the ABI between software and Broadcom switch hardware.
- Risks/study notes: many registers reuse names with per-family offsets/encodings, so the suffixes are semantically important. If tracing a behavior, map both the page/offset and the family-specific encoding path chosen in `b53_common.c`.

## `sources/bpf-next/drivers/net/dsa/b53/b53_serdes.c`
- Purpose: SerDes/SGMII PCS support for Northstar Plus style B53 switch lanes.
- Important symbols: lane/block access helpers (`b53_serdes_*`), PCS ops `b53_pcs_ops`, exported helpers `b53_serdes_link_set()`, `b53_serdes_phylink_get_caps()`, `b53_serdes_phylink_mac_select_pcs()`, and `b53_serdes_init()`.
- Dependencies/integration: layered on top of common B53 register access and exposed to phylink through backend-provided `serdes_map_lane`/PCS selection hooks. Only backends that wire these hooks, notably SRAB, can use this logic.
- Risks/study notes: lane selection is cached in `dev->serdes_lane`; correctness assumes serialized register access via the core mutexed wrappers. Capability reporting is lane-specific, with lane 0 advertising 2500Base-X while lane 1 is limited to 1000Base-X/SGMII.

## `sources/bpf-next/drivers/net/dsa/b53/b53_serdes.h`
- Purpose: SerDes register/block definitions and public helper declarations for optional B53 SerDes support.
- Important symbols: `B53_SERDES_PAGE`, block offsets like `SERDES_DIGITAL_BLK`, status/control bit definitions, inline `b53_serdes_map_lane()`, and `b53_serdes_init()` stub behavior under `!CONFIG_B53_SERDES`.
- Dependencies/integration: included by SerDes users such as `b53_srab.c` and the SerDes implementation itself. It bridges optional compilation of SerDes support into the rest of the B53 code.
- Risks/study notes: the `#if IS_ENABLED(CONFIG_B53_SERDES)` stub makes lack of SerDes support explicit and safe; backend code must handle `-ENODEV` or `B53_INVALID_LANE` paths.

## `sources/bpf-next/drivers/net/dsa/b53/b53_spi.c`
- Purpose: SPI-backed B53 transport driver and register-access implementation.
- Important symbols: SPI framing helpers (`b53_spi_read_reg`, `b53_spi_clear_status`, `b53_prepare_reg_access`, `b53_spi_prepare_reg_read`), typed read/write methods in `b53_spi_ops`, and SPI probe/remove/shutdown.
- Dependencies/integration: uses `spi_write_then_read`/`spi_write`, unaligned LE helpers, and passes the transport ops to `b53_switch_alloc()/register()`. OF and `spi_device_id` tables both map chip compatibles/names to this backend.
- Risks/study notes: every access requires status clearing and page selection, so timeout handling around `SPIF`/`RACK` is critical. Data is explicitly little-endian on the wire; the read/write helpers are the place to inspect if a register appears byte-swapped.

## `sources/bpf-next/drivers/net/dsa/b53/b53_srab.c`
- Purpose: SRAB-backed B53 transport driver for iProc/Northstar class SoCs, including optional per-port IRQ handling and SerDes lane integration.
- Important symbols: SRAB bridge registers (`B53_SRAB_*`), grant/operation helpers (`b53_srab_request_grant`, `b53_srab_op`), `b53_srab_ops`, per-port interrupt bookkeeping in `struct b53_srab_port_priv`, mux parsing in `b53_srab_mux_init()`, and optional SerDes lane mapping for ports 4/5.
- Dependencies/integration: platform-device based, uses MMIO bridge registers rather than direct switch mapping, integrates optional port IRQs into `b53_port_event()`, and wires SerDes support into phylink via `phylink_mac_select_pcs`, `serdes_map_lane`, and `serdes_link_set`.
- Risks/study notes: SRAB access is serialized by an explicit request/grant handshake before each op, so grant timing failures are a core risk. IRQ handling is optional per port and mainly meaningful for SGMII ports. Port mux configuration is essential for understanding whether ports 4/5 behave as SerDes, RGMII, GMII, or something else.
