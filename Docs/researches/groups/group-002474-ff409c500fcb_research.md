## `sources/bpf-next/drivers/net/ethernet/ibm/emac/core.c`
Purpose: main IBM PPC 4xx on-chip EMAC netdev driver. It owns probe/remove, netdev ops, RX/TX datapath, PHY/MDIO handling, link state work, ethtool/ioctl support, and coordination with MAL, ZMII, RGMII, and TAH helper blocks.

- Important symbols: `emac_probe/remove`, `emac_open/close`, `emac_configure`, `emac_reset`, `emac_init_phy`, `emac_start_xmit`/`emac_start_xmit_sg`, `emac_poll_rx`, `emac_poll_tx`, `emac_irq`, `emac_ethtool_ops`, `emac_netdev_ops`/`emac_gige_netdev_ops`. Static globals `busy_phy_map`, `emac_boot_list`, and `emac_phy_map_lock` drive PHY-ID allocation and probe ordering.
- Configuration and HW behavior: heavily device-tree driven via properties like `mal-device`, `*-channel`, `phy-address`, `phy-map`, `*-fifo-size*`, `*-device`, `max-frame-size`, `clock-frequency`, `phy-handle`; feature bits are derived from `compatible` strings and booleans such as `has-inverted-stacr-oc` and `has-new-stacr-staopc`. Compile-time behavior depends on `CONFIG_IBM_EMAC_*` and `CONFIG_PPC_DCR_NATIVE`.
- Dependencies: register definitions from `emac.h`, runtime state from `core.h`, DMA/NAPI transport via `mal.*`, optional PHY bridge/control via `zmii.*`, `rgmii.*`, checksum assist via `tah.*`, PHY abstraction via `phy.*`, and Linux OF/MDIO/netdev/ethtool APIs.
- Integration role: this is the orchestrator. Probe waits for helper platform devices, registers a MAL “commac”, maps EMAC registers, attaches optional bridge/TAH blocks, discovers/attaches PHY, then exposes one Linux netdev. RX/TX completion is polled through MAL callbacks; EMAC IRQ only updates error stats.
- Risks: RX/TX paths intentionally skip `dma_unmap_*` for mapped descriptors based on 4xx DMA semantics; portability outside this assumption would be dangerous. Reset/link flows are complex and feature-gated, with clock-source workarounds and partial-reset logic to avoid TX hangs. `busy_phy_map` is global, not per-ASIC. Several timeout loops busy-wait in microseconds. Multiframe RX assembly and SG TX descriptor accounting are error-prone areas.
- Study notes: follow the lifecycle `probe -> emac_init_config -> emac_wait_deps -> mal_register_commac -> emac_init_phy -> register_netdev`, then `open -> emac_configure -> enable MAL/EMAC`, then NAPI/MAL callbacks for steady-state RX/TX. The jumbo-MTU path (`emac_change_mtu`/`emac_resize_rx_ring`) is central for understanding runtime reconfiguration.

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/core.h`
Purpose: shared driver state and helper definitions for the EMAC core and companion blocks.

- Important symbols: `struct emac_instance` is the central per-netdev state object. `struct emac_stats` and `struct emac_error_stats` back ethtool/legacy counters. Inline helpers `emac_rx_size`, `emac_rx_skb_size`, `emac_rx_sync_size`, `emac_has_feature`, `emac_xaht_base`, `emac_gaht_base` capture buffer sizing and hash-table layout.
- Configuration: `NUM_TX_BUFF`/`NUM_RX_BUFF` come from `CONFIG_IBM_EMAC_TXB/RXB`; feature flags such as `EMAC_FTR_EMAC4`, `EMAC_FTR_HAS_TAH`, `EMAC_FTR_460EX_PHY_CLK_FIX`, `EMAC_APM821XX_REQ_JUMBO_FRAME_SIZE` define SoC-specific behavior.
- Dependencies: includes `emac.h`, `phy.h`, `zmii.h`, `rgmii.h`, `mal.h`, `tah.h`, `debug.h`; this header is the glue layer tying all EMAC submodules together.
- Integration role: all source files manipulating EMAC instances depend on this layout being stable. XAHT/GAHT macros parameterize multicast hash register layout across EMAC4 and EMAC4SYNC variants.
- Risks: stats layout must stay synchronized with the string table in `core.c`; feature-mask logic mixes compile-time possible bits with runtime detected bits, so silent config mismatches are possible. Descriptor counts are capped at 256 with a preprocessor error.
- Study notes: `struct emac_instance` tells you almost everything the driver manages: platform-device dependencies, PHY/link work, optional bridges, descriptor rings, skb arrays, stats, and synchronization primitives.

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/debug.h`
Purpose: debug-print macros for EMAC, MAL, ZMII, and RGMII components.

- Important symbols: `DBG`, `DBG2`, `MAL_DBG`, `ZMII_DBG`, `RGMII_DBG`, `EMAC_DBG`, and `NL`.
- Configuration: output is gated by `CONFIG_IBM_EMAC_DEBUG`; `DBG_LEVEL` is either 0 or 1 here, so `DBG2` is effectively disabled unless manually changed.
- Dependencies: includes `core.h`; logs use `%pOF` with `of_node` from device state.
- Integration role: all EMAC-family sources use these macros for trace logging without carrying local `pr_debug` conventions.
- Risks: macro signatures are inconsistent in the disabled branch (`DBG(f,x...)` vs enabled `DBG(d,f,x...)`), but current call sites rely on preprocessing shape used by the enabled/disabled definitions.
- Study notes: the driver mostly uses these as lightweight breadcrumbs around resets, link changes, descriptor flow, and helper-block operations.

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/emac.h`
Purpose: EMAC register map and bit definitions for all supported core variants.

- Important symbols: `struct emac_regs` models common registers plus variant-specific unions for EMAC4 and EMAC4SYNC. Macros define MR0/MR1/TMR/RMR/ISR/STACR/TRTR fields and descriptor status/control bits such as `EMAC_TX_CTRL_*`, `EMAC_TX_ST_*`, `EMAC_RX_ST_*`.
- Configuration/HW semantics: bitfields encode speed/duplex, FIFO sizing, pause flow control, multicast filtering, MDIO transactions, and interrupt causes. Macros like `EMAC4_MR1_OBCI(freq)` and `EMAC_STACR_OPBC(freq)` derive register values from bus frequency.
- Dependencies: used by core, PHY, bridge, and TAH code for raw register programming and error decoding.
- Integration role: this is the ABI contract with the EMAC hardware. `core.c` computes register images almost entirely through these macros.
- Risks: variant unions require correct feature detection; wrong selection would write the wrong register block. Some macros encode “zero means enabled” style fields (`EMAC_MR1_JPSM`, `EMAC_MR1_MWSW_001`) that are easy to misread.
- Study notes: read `struct emac_regs` together with `emac_configure()` in `core.c`; that pairing explains which registers are touched at open/reset time and why.

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/mal.c`
Purpose: implements the Memory Access Layer transport shared by one or more EMACs. MAL owns descriptor rings, DCR programming, IRQ handling, and NAPI polling that multiplexes attached commac clients.

- Important symbols: `mal_register_commac`, `mal_unregister_commac`, `mal_set_rcbs`, `mal_enable/disable_{tx,rx}_channel`, `mal_poll_add/del`, `mal_poll`, `mal_probe/remove`, plus IRQ handlers `mal_txeob`, `mal_rxeob`, `mal_txde`, `mal_rxde`, `mal_serr`, `mal_int`.
- Configuration: version and features come from OF compatibility (`ibm,mcmal`, `ibm,mcmal2`, `ibm,mcmal-405ez`) and Kconfig flags for `MAL_FTR_CLEAR_ICINTSTAT` / `MAL_FTR_COMMON_ERR_INT`. BD ring size is derived from `NUM_TX_BUFF`, `NUM_RX_BUFF`, and MAL channel counts.
- Dependencies: depends on `core.h` for debug and register-dump headers, `mal.h` for DCR/register definitions and `struct mal_instance`, and Linux OF/platform/IRQ/NAPI/DMA APIs.
- Integration role: EMAC instances register a `struct mal_commac` with per-device callbacks. MAL NAPI first frees TX completions for all commacs, then budget-dispatches RX polling. This is the shared DMA/event engine underneath EMAC datapath.
- Risks: DCR programming is architecture-specific; the RX enable/disable channel bit remapping for channels divisible by 8 is easy to miss. IRQ/NAPI sequencing is subtle: EOB IRQs are disabled during polling, RXDE can mark channels stopped, and the “rotting packet” retry path can reschedule poll after completion.
- Study notes: understand MAL as a shared scheduler. `mal_poll()` is the key routine: it explains why EMAC RX/TX routines are callback-style rather than direct IRQ handlers.

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/mal.h`
Purpose: declares MAL register definitions, descriptor format, client interface, instance state, and helper APIs.

- Important symbols: `struct mal_descriptor`, `struct mal_commac_ops`, `struct mal_commac`, `struct mal_instance`, DCR register macros (`MAL_CFG`, `MAL_ESR`, `MAL_TX*`, `MAL_RX*`), descriptor bits (`MAL_RX_CTRL_*`, `MAL_TX_CTRL_*`), and helpers like `mal_rx_size`, `mal_tx_chunks`, `MAL_CHAN_MASK`.
- Configuration: feature flags `MAL_FTR_CLEAR_ICINTSTAT` and `MAL_FTR_COMMON_ERR_INT` are Kconfig-gated; max TX/RX size is fixed at 4080 bytes.
- Dependencies: used directly by `core.c` and implemented by `mal.c`. It also exports ethtool register dump structures.
- Integration role: defines the contract between EMAC commac users and the shared MAL engine, including callback entry points and flag bits like `MAL_COMMAC_RX_STOPPED` / `MAL_COMMAC_POLL_DISABLED`.
- Risks: descriptor sizes and channel-offset calculations are central to DMA ring correctness. The comment about “MAL version” not matching IBM terminology matters when comparing against external docs.
- Study notes: if analyzing datapath layout, start with `mal_descriptor`, `mal_tx_bd_offset`, and `mal_rx_bd_offset`; those explain how one coherent BD allocation is partitioned across all channels.

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/phy.c`
Purpose: local PHY support layer for legacy EMAC probing and control, including generic MII logic and a small table of vendor-specific init hooks.

- Important symbols: `emac_mii_phy_probe`, `emac_mii_reset_phy`, `emac_mii_reset_gpcs`, generic ops `genmii_setup_aneg`, `genmii_setup_forced`, `genmii_poll_link`, `genmii_read_link`, and PHY-specific init routines for CIS8201, Marvell 88E1111/1112, ET1011C, and AR8035.
- Dependencies: uses `struct mii_phy` / `struct mii_phy_def` from `phy.h`, raw MDIO access supplied by `core.c`, and Linux MII constants from `<linux/mii.h>`/`<linux/ethtool.h>`.
- Integration role: `core.c` uses this path when there is no modern `phy-handle`/phylib attachment path. It probes PHY IDs over MDIO, assigns a `mii_phy_def`, derives supported modes, and drives link negotiation through its own callback table.
- Risks: this is a parallel PHY stack beside phylib-based handling in `core.c`; mixed paths increase complexity. Several init functions write magic register values copied from firmware/u-boot comments. `emac_mii_reset_gpcs()` has SGMII-specific hardcoded register writes.
- Study notes: the driver supports two PHY worlds: old custom `mii_phy` probing here, and newer `phy_device`/MDIO bus registration in `core.c`. Keep those flows separate when reading.

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/phy.h`
Purpose: declarations for the local PHY abstraction used by the EMAC driver.

- Important symbols: `struct mii_phy_ops`, `struct mii_phy_def`, `struct mii_phy`, and exported helpers `emac_mii_phy_probe`, `emac_mii_reset_phy`, `emac_mii_reset_gpcs`.
- Dependencies: used by both `core.c` and `phy.c`; `struct mii_phy` embeds function pointers for host-provided MDIO reads/writes via `struct net_device`.
- Integration role: this header defines the old-style PHY control interface that the core driver can swap in regardless of specific PHY vendor.
- Risks: it duplicates concepts now handled by phylib; fields like `features`/`advertising` use legacy `SUPPORTED_*` and `ADVERTISED_*` bitmasks, so conversion is needed when bridging to modern ethtool APIs.
- Study notes: `mii_phy` is intentionally lightweight: state, MDIO accessors, negotiated parameters, and a selected `mii_phy_def`.

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/rgmii.c`
Purpose: platform driver for the RGMII bridge block used by some EMAC instances for PHY interface selection, speed selection, and optional shared MDIO routing.

- Important symbols: `rgmii_attach`, `rgmii_detach`, `rgmii_set_speed`, `rgmii_get_mdio`, `rgmii_put_mdio`, `rgmii_probe`, `rgmii_dump_regs`.
- Configuration: mode validation and FER bit programming depend on `phy_interface_t`; `has-mdio` OF property and `ibm,rgmii-axon` compatibility enable MDIO-routing support.
- Dependencies: register/instance declarations from `rgmii.h`, EMAC debug macros, OF/platform APIs, and `phy_modes()` stringification from the PHY framework.
- Integration role: `core.c` attaches an EMAC input to one RGMII bridge, then uses this block to switch speed and serialize MDIO ownership when multiple EMACs share the bridge.
- Risks: MDIO routing holds the same mutex across `get_mdio`/`put_mdio`, so callers must be paired correctly. Mode mapping accepts `PHY_INTERFACE_MODE_MII` by aliasing it to GMII-style enable bits, which is hardware-specific.
- Study notes: this is not a full MAC/PHY driver; it is a shared control block that gates signals between EMAC and external PHYs.

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/rgmii.h`
Purpose: public declarations for the RGMII bridge helper.

- Important symbols: `struct rgmii_regs`, `struct rgmii_instance`, `EMAC_RGMII_FLAG_HAS_MDIO`, and the attach/speed/MDIO/register-dump APIs.
- Configuration: all APIs compile to stubs when `CONFIG_IBM_EMAC_RGMII` is disabled.
- Dependencies: consumed by `core.h`/`core.c` and implemented in `rgmii.c`.
- Integration role: provides a clean optional dependency layer so EMAC core can compile regardless of RGMII support.
- Risks: stubbed-out build mode returns `-ENXIO` on attach, so feature-bit setup in `core.c` must stay consistent with Kconfig or probe will fail.
- Study notes: this header is mostly interface and stub logic; the real behavioral detail is in `rgmii.c`.

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/tah.c`
Purpose: platform driver and small helper API for the TAH checksum-assist block.

- Important symbols: `tah_attach`, `tah_detach`, `tah_reset`, `tah_probe`, `tah_dump_regs`.
- Configuration/HW behavior: `tah_reset()` performs soft reset and programs mode register for checksum verification, 10KB TX FIFO, and related enable bits.
- Dependencies: uses `tah.h` register/state definitions and `core.h` ethtool register header types.
- Integration role: EMAC core attaches to TAH when available, resets it during EMAC reconfiguration, and enables TX checksum offload / SG TX behavior for gige paths.
- Risks: attach/detach currently only update a user count; no channel-specific programming occurs despite the API taking `channel`. Timeout handling is a tight decrement loop with only a printk on failure.
- Study notes: this block is deliberately thin; most feature semantics show up in `core.c` where `EMAC_FTR_HAS_TAH` changes TX/RX checksum behavior and bad-descriptor masks.

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/tah.h`
Purpose: declarations and register definitions for the TAH helper block.

- Important symbols: `struct tah_regs`, `struct tah_instance`, `TAH_MR_*` bit definitions, and optional API prototypes/stubs.
- Configuration: APIs become no-ops or `-ENXIO` when `CONFIG_IBM_EMAC_TAH` is disabled.
- Dependencies: used by `core.h`, `core.c`, and `tah.c`.
- Integration role: lets the EMAC core optionally expose checksum-offload related behavior without hard-linking the implementation.
- Risks: register model is minimal; only the mode register is actively manipulated in visible code.
- Study notes: pair this with `emac_tx_csum()` and `emac_rx_csum()` in `core.c` to see how TAH affects packet checksum state.

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/zmii.c`
Purpose: platform driver for the ZMII bridge block handling MII/RMII/SMII mode selection, speed control, and MDIO routing.

- Important symbols: `zmii_attach`, `zmii_detach`, `zmii_get_mdio`, `zmii_put_mdio`, `zmii_set_speed`, `zmii_probe`, `zmii_dump_regs`.
- Configuration: supports `PHY_INTERFACE_MODE_MII`, `RMII`, `SMII`, and legacy autodetection from firmware-programmed `FER` when mode is unspecified. The bridge forces one common mode for all users.
- Dependencies: uses `zmii.h` plus `core.h` for debug and ethtool headers; depends on OF/platform/ioremap APIs.
- Integration role: `core.c` may attach an EMAC to ZMII for interface-mode setup or MDIO sharing, especially on older boards using MII-family PHY connections.
- Risks: autodetection from boot firmware state is backward-compatibility behavior and can surprise board ports. `zmii_get_mdio()`/`zmii_put_mdio()` hold/release a mutex across caller operations, so mispaired calls would deadlock or unlock incorrectly.
- Study notes: contrast with RGMII: ZMII has shared bridge-wide mode state, while RGMII primarily configures per-input function and speed.

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/zmii.h`
Purpose: public declarations for the ZMII bridge helper.

- Important symbols: `struct zmii_regs`, `struct zmii_instance`, and the attach/speed/MDIO/register-dump APIs.
- Configuration: all entry points stub out when `CONFIG_IBM_EMAC_ZMII` is disabled.
- Dependencies: consumed by `core.h`/`core.c` and implemented in `zmii.c`.
- Integration role: optional abstraction for a shared PHY bridge block without forcing unconditional linkage from the EMAC core.
- Risks: `mode` is stored once per bridge, so multi-user disagreement is rejected at attach time.
- Study notes: the saved firmware `FER` value is exposed only here and in `zmii.c`; that is the basis of the legacy autodetect path.

## `sources/bpf-next/drivers/net/ethernet/ibm/ibmveth.c`
Purpose: IBM Power virtual Ethernet driver for VIO/PHYP environments. It implements hypervisor-backed TX/RX queues, buffer-pool management, ethtool/sysfs controls, offload negotiation, MTU/channel changes, and KUnit tests.

- Important symbols: open/close/reset path (`ibmveth_open`, `ibmveth_close`, `ibmveth_reset`), RX buffer management (`ibmveth_replenish_buffer_pool`, `ibmveth_remove_buffer_from_pool`, `ibmveth_rxq_get_buffer`, `ibmveth_poll`), TX path (`ibmveth_start_xmit`, `ibmveth_send`), feature toggles (`ibmveth_set_csum_offload`, `ibmveth_set_tso`, `ibmveth_set_features`), probe/remove, sysfs pool handlers, and embedded KUnit tests at file end.
- Configuration: module params `tx_copybreak`, `rx_copybreak`, `rx_flush`, `old_large_send`; feature discovery via hypervisor attributes from `h_illan_attributes`; runtime queue count via `netif_set_real_num_tx_queues`; KUnit support under `CONFIG_IBMVETH_KUNIT_TEST`.
- Dependencies: hypervisor calls and VIO plumbing from `ibmveth.h`, `asm/hvcall.h`, `asm/vio.h`, and IOMMU/firmware helpers; standard netdev/NAPI/GRO/skb APIs; sysfs kobject support.
- Integration role: this is a standalone virtual NIC driver, not related to the EMAC/MAL stack. It presents one VIO-backed netdev, maintains several RX buffer pools, submits/harvests hypervisor buffers, and uses long-term mapped TX buffers per TX queue.
- Risks: RX replenish/error handling is subtle, especially multi-buffer hcall fallback and correlator-based pool/index ownership. Many configuration changes restart the device synchronously. TX path copies the entire skb into per-queue long-term buffers instead of mapping skb fragments directly. Some warnings schedule reset work on structural inconsistencies. Sysfs pool mutation closes/reopens the device under RTNL.
- Study notes: the core design is “queue of correlators into buffer pools.” Read `ibmveth_replenish_buffer_pool`, `ibmveth_rxq_harvest_buffer`, and `ibmveth_poll` as a set. The KUnit tests only cover invalid correlator/null-buffer error paths, not happy-path dataplane logic.

## `sources/bpf-next/drivers/net/ethernet/ibm/ibmveth.h`
Purpose: hypervisor ABI definitions, driver constants, buffer/queue structures, and inline hcall wrappers for `ibmveth`.

- Important symbols: hcall wrappers `h_register_logical_lan`, `h_free_logical_lan`, `h_add_logical_lan_buffer(s)`, `h_send_logical_lan`, `h_illan_attributes`, `h_multicast_ctrl`, `h_change_logical_lan_mac`; data structures `struct ibmveth_buff_pool`, `struct ibmveth_rx_q`, `struct ibmveth_adapter`, `struct ibmveth_buf_desc`, `struct ibmveth_rx_q_entry`.
- Configuration: default pool sizes/counts/active flags are file-scope arrays (`pool_size`, `pool_count`, `pool_count_cmo`, `pool_active`); constants define MTU bounds, maximum queue counts, max RX buffers per hcall, and minimal LSO MSS.
- Dependencies: consumed entirely by `ibmveth.c`; relies on Power hypervisor hcall interfaces and VIO device semantics.
- Integration role: defines the software-visible contract with PHYP: buffer descriptors, RXQ entry layout, multicast/filter control flags, and offload capability bits.
- Risks: `pool_size`, `pool_count`, and related arrays are mutable globals in a header, which is unusual but works because only one C file includes it here. Endianness of `ibmveth_buf_desc_fields` is explicitly handled via conditional field ordering; that is ABI-critical.
- Study notes: this header encodes the whole device model. Understanding correlators (`pool << 32 | index`) and RXQ flag bits is essential before reading `ibmveth_poll()`.
