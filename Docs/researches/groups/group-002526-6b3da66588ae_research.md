## `sources/bpf-next/drivers/net/ethernet/jme.c`
- Purpose: main Linux PCI driver implementation for JMicron JMC250/JMC260 Ethernet MAC/PHY, covering probe/remove, PHY/MDIO control, DMA ring management, TX/RX paths, interrupts, NAPI/tasklets, power management, ethtool, EEPROM, WoL, and pseudo hot-plug logic.
- Important symbols/configuration:
  - Module params `force_pseudohp`, `no_pseudohp`, `no_extplug` alter aggressive power / pseudo hot-plug behavior.
  - Core lifecycle: `jme_init_one()`, `jme_open()`, `jme_close()`, `jme_remove_one()`, `jme_suspend()`, `jme_resume()`, `jme_shutdown()`.
  - PHY/MDIO: `jme_mdio_read()`, `jme_mdio_write()`, `jme_reset_phy_processor()`, `jme_phy_calibration()`, `jme_phy_setEA()`, `jme_restart_an()`.
  - MAC/rings: `jme_setup_{tx,rx}_resources()`, `jme_enable_{tx,rx}_engine()`, `jme_disable_{tx,rx}_engine()`, `jme_start_xmit()`, `jme_process_receive()`, `jme_tx_clean_tasklet()`.
  - Interrupt/polling: `jme_intr_msi()`, `jme_intr()`, `jme_msi()`, `jme_poll()`, PCC helpers (`jme_dynamic_pcc()`, `jme_start_pcc_timer()`).
  - Ethtool hooks exposed through `jme_ethtool_ops`; netdev entry points via `jme_netdev_ops`.
- Dependencies:
  - Linux PCI, netdev, ethtool, MII/PHY, DMA mapping, NAPI, tasklets, workqueues, PM.
  - Register/bit definitions and adapter layout come from `jme.h`.
- Integration role:
  - Binds to PCI IDs `JMC250`/`JMC260`, ioremaps BAR0, registers a netdevice, then coordinates PCI config space, MMIO MAC blocks, internal PHY, and DMA rings.
  - Uses NAPI conditionally with a polling flag; otherwise RX/TX cleaning happens in tasklets.
- Risks:
  - Heavy concurrency surface: mixed tasklets, workqueue, atomics, NAPI, and IRQ paths around `link_changing`, `rx_cleaning`, `tx_cleaning`, and `rx_empty`.
  - Error handling in TX path is fragile: `jme_fill_tx_desc()` failure after `jme_alloc_txdesc()` consumes ring space but `jme_start_xmit()` still returns `NETDEV_TX_OK`.
  - Busy-wait loops (`udelay`, `mdelay`, polling MMIO/MDIO) can stall on broken hardware.
  - Several chip-revision workarounds and power-state branches imply hardware-specific behavior is hard to reason about without datasheet validation.
- Study notes:
  - Read with `jme.h` side-by-side; most logic is register programming.
  - Track the link-change flow: IRQ -> `linkch_task` -> stop engines/free rings -> `jme_check_link()` -> reallocate/restart.
  - TX descriptor usage is two-plus-fragments: one control/header descriptor plus mapped head and frag descriptors.

## `sources/bpf-next/drivers/net/ethernet/jme.h`
- Purpose: hardware contract/header for the JME driver: register map, descriptor formats, driver constants, adapter state, helper inlines, and small hardware-specific predicates.
- Important symbols/configuration:
  - Driver IDs/version: `DRV_NAME`, `DRV_VERSION`, PCI device IDs.
  - Descriptor structs: `struct txdesc`, `struct rxdesc`, `struct jme_buffer_info`, `struct jme_ring`.
  - Per-device state: `struct jme_adapter`.
  - Register ranges and offsets: `enum jme_iomap_regs`, `JME_MAC/JME_PHY/JME_MISC/JME_RSS`.
  - Bitfields for TX/RX engines, interrupts, PHY link state, PM, SMB/EEPROM, PCC, APMC.
  - MMIO helpers: `jread32()`, `jwrite32()`, `jwrite32f()`.
  - Inline compatibility/workaround selectors: `is_buggy250()`, `new_phy_power_ctrl()`.
- Dependencies:
  - Linux interrupt/NAPI/netdev/MII types; all runtime behavior is consumed by `jme.c`.
- Integration role:
  - Encodes the ABI between software and device: descriptor ownership bits, completion bits, DMA alignment, register semantics, IRQ masks, and private PCI config registers.
  - Also hides some kernel-version abstractions via NAPI macros.
- Risks:
  - Many numeric register values and private PCI offsets are opaque; maintenance depends on preserving exact bit usage.
  - `RXWBFLAG_MF` and `RXWBFLAG_64BIT` both map to `0x2000`, which is intentional only if descriptor context differs; easy to misuse.
  - `jwrite32()` reads back for debug only under `REG_DEBUG`; normal ordering relies on callers using barriers correctly.
- Study notes:
  - Start from `struct jme_adapter`, then `enum jme_iomap_regs`, then descriptor definitions.
  - The header reveals which features are truly hardware-supported: checksum offload, TSO, VLAN tagging, wake patterns, adaptive interrupt coalescing.

## `sources/bpf-next/drivers/net/ethernet/korina.c`
- Purpose: platform driver for the IDT RC32434 “Korina” on-chip Ethernet controller, implementing descriptor-ring DMA TX/RX, MDIO/MII management, NAPI RX, media polling, and restart-on-timeout.
- Important symbols/configuration:
  - Hardware register overlays: `struct eth_regs`, `struct dma_reg`, `struct dma_desc`.
  - Ring sizes and MTU assumptions: `KORINA_NUM_RDS/TDS = 64`, fixed `KORINA_RBSIZE = 1536`.
  - Core flow: `korina_probe()`, `korina_open()`, `korina_close()`, `korina_init()`, `korina_restart_task()`.
  - Data paths: `korina_send_packet()`, `korina_rx()`, `korina_tx()`.
  - MDIO: `korina_mdio_wait()`, `korina_mdio_read()`, `korina_mdio_write()`.
  - Media handling: `korina_check_media()`, timer-based `korina_poll_media()`.
- Dependencies:
  - Platform resources/IRQs, coherent DMA memory, MII helpers, NAPI, OF MAC address parsing, optional MDIO clock input.
- Integration role:
  - Integrates a MAC block plus separate RX/TX DMA engines exposed as named resources/IRQs.
  - Registers a standard netdevice with ethtool link settings via `mii_if_info`.
- Risks:
  - Driver explicitly documents a hardware erratum: RX `ETH_RX_FD` is unreliable.
  - MTU support is effectively capped by hardcoded receive buffer size; no jumbo support.
  - Descriptor-chain management is custom and stateful (`*_chain_head/tail/status`), making TX queue bugs or restart edge cases likely.
  - Some recovery paths free rings and re-init asynchronously in workqueue context; failures can leave device partially restarted.
- Study notes:
  - Follow the DMA chaining logic in `korina_send_packet()` and `korina_tx_dma_interrupt()` together.
  - RX completion depends on “used byte count” via `DMA_COUNT(rd->control)` and device status bits, not just ownership flags.

## `sources/bpf-next/drivers/net/ethernet/lantiq_etop.c`
- Purpose: Lantiq ETOP SoC Ethernet MAC driver using the shared `xway_dma` engine and Linux phylib/MDIO.
- Important symbols/configuration:
  - Global MMIO base `ltq_etop_membase`; register helpers `ltq_etop_r32/w32`.
  - Static DMA channel assignment: TX channel `1`, RX channel `6`.
  - Core lifecycle: `ltq_etop_probe()`, `ltq_etop_init()` via `.ndo_init`, `ltq_etop_open()`, `ltq_etop_stop()`, `ltq_etop_remove()`.
  - DMA/NAPI: `ltq_etop_hw_init()`, `ltq_etop_poll_rx()`, `ltq_etop_poll_tx()`, `ltq_etop_dma_irq()`.
  - MDIO/phylib: `ltq_etop_mdio_init()`, `ltq_etop_mdio_rd()`, `ltq_etop_mdio_wr()`, `ltq_etop_mdio_probe()`.
- Dependencies:
  - Lantiq SoC helpers (`ltq_r32`, PMU, platform data), `xway_dma`, phylib, platform properties `lantiq,tx-burst-length` and `lantiq,rx-burst-length`.
- Integration role:
  - Bridges platform data (`struct ltq_eth_data`) and device properties into PPE/ETOP register programming plus DMA setup.
  - Uses separate NAPI instances per active RX/TX DMA channel.
- Risks:
  - `ltq_etop_alloc_skb()` maps DMA then overwrites descriptor address with `CPHYSADDR(ch->skb[..]->data)`, which is visibly inconsistent with the mapping result.
  - `.ndo_init` performs hardware bring-up and can unregister/free the netdev on failure, which is unusual and worth tracing carefully.
  - No visible checksum/TSO offload logic; receive path is minimal and uses `netif_receive_skb()`.
  - Global `ltq_etop_membase` implies only one active mapping assumption.
- Study notes:
  - Read together with `xway_dma` definitions; descriptor control fields are external.
  - PHY link callback is intentionally empty; phylib handles state while MAC config is mostly static.

## `sources/bpf-next/drivers/net/ethernet/lantiq_xrx200.c`
- Purpose: Lantiq/Intel XRX200 PMAC network driver using `xway_dma`, with fragment-based RX assembly and dedicated PMAC register programming.
- Important symbols/configuration:
  - DMA sizing: `XRX200_DMA_DATA_LEN`, burst length `8`, helper sizing functions `xrx200_max_frame_len()`, `xrx200_buffer_size()`, `xrx200_skb_size()`.
  - PMAC registers/bits: `PMAC_RX_IPG`, `PMAC_HD_CTL`, and related header/CRC/tag controls.
  - Lifecycle: `xrx200_probe()`, `xrx200_open()`, `xrx200_close()`, `xrx200_remove()`.
  - DMA/NAPI: `xrx200_dma_init()`, `xrx200_poll_rx()`, `xrx200_tx_housekeeping()`, `xrx200_dma_irq()`.
  - RX assembly: `xrx200_hw_receive()` chains multi-descriptor packets via `frag_list`/`next`.
- Dependencies:
  - Platform IRQs/resources, `xway_dma`, clock framework, OF MAC address retrieval.
- Integration role:
  - Exposes one netdevice backed by separate RX/TX DMA channels and a PMAC register block.
  - Uses NAPI for both RX and TX cleanup; configures PMAC to add/remove headers and CRC around the switch/PMAC boundary.
- Risks:
  - TX path maps DMA but TX completion only `consume_skb()` and clears descriptors; no visible `dma_unmap_single()` in housekeeping.
  - RX path allocates raw fragments, rebuilds SKBs with `build_skb()`, and supports multi-descriptor packets; bugs here can corrupt length/truesize accounting.
  - `xrx200_change_mtu()` only reallocates RX buffers when MTU grows, with partial rollback logic and live-ring mutation.
- Study notes:
  - Focus on PMAC header mode bits first; they explain why RX/TX framing differs from simpler MAC drivers.
  - The receive path’s SOP/EOP handling is the most distinctive logic in this file.

## `sources/bpf-next/drivers/net/ethernet/litex/Kconfig`
- Purpose: Kconfig entry point for LiteX Ethernet support.
- Important symbols/configuration:
  - `NET_VENDOR_LITEX`: vendor menu gate, defaults `y`.
  - `LITEX_LITEETH`: tristate driver option, depends on `OF && HAS_IOMEM`.
- Dependencies:
  - Device-tree based probing and MMIO access are required by configuration.
- Integration role:
  - Makes the LiteX LiteEth driver selectable in the vendor Ethernet menu.
- Risks:
  - No `select PHYLIB`; consistent with the visible LiteEth driver being MAC-buffer/IRQ based with no phylib integration.
- Study notes:
  - Small file; main value is build gating and dependency expectations.

## `sources/bpf-next/drivers/net/ethernet/litex/Makefile`
- Purpose: build wiring for LiteX Ethernet drivers.
- Important symbols/configuration:
  - `obj-$(CONFIG_LITEX_LITEETH) += litex_liteeth.o`
- Dependencies:
  - Directly tied to `LITEX_LITEETH` Kconfig symbol.
- Integration role:
  - Ensures the single LiteEth object is built when the config is enabled.
- Risks:
  - None visible beyond standard Kbuild coupling.
- Study notes:
  - Confirms there is only one driver implementation in this LiteX subtree subset.

## `sources/bpf-next/drivers/net/ethernet/litex/litex_liteeth.c`
- Purpose: simple platform netdriver for LiteX LiteEth soft-core Ethernet, using MMIO FIFO/slot buffers and a single IRQ handler.
- Important symbols/configuration:
  - Register layout split into MAC buffer control and PHY/MDIO area constants, though PHY/MDIO registers are not used in visible code.
  - Private state `struct liteeth` tracks MMIO bases, slot counts, slot size, current TX/RX slot.
  - Core entry points: `liteeth_probe()`, `liteeth_open()`, `liteeth_stop()`, `liteeth_start_xmit()`, `liteeth_interrupt()`, `liteeth_rx()`.
  - Device-tree properties: `litex,rx-slots`, `litex,tx-slots`, `litex,slot-size`.
- Dependencies:
  - LiteX MMIO helpers (`litex_read8/16/32`, `litex_write8/16`), platform resources, OF MAC address support, per-CPU software stats.
- Integration role:
  - Maps one “mac” region plus one shared “buffer” region, partitions buffer memory into RX then TX slots, and plugs into the Linux net stack with software stats.
- Risks:
  - No DMA API, no NAPI, and no phylib; throughput/interrupt mitigation is minimal.
  - RX length validation only checks `0 < len <= 2048`; actual slot size may differ, so correctness depends on hardware respecting configured slot boundaries.
  - TX queue wake/stop relies on reader event bits rather than queue depth tracking.
- Study notes:
  - This is a slot-buffered MMIO design, not descriptor DMA.
  - `dev_sw_netstats_*` plus `ndo_get_stats64` indicate a mostly software-accounted fast path.

## `sources/bpf-next/drivers/net/ethernet/marvell/Kconfig`
- Purpose: Marvell Ethernet vendor Kconfig menu for multiple MAC/MDIO drivers and subdirectories.
- Important symbols/configuration:
  - Vendor gate `NET_VENDOR_MARVELL`, default `y`, with broad architecture/network dependencies.
  - Driver symbols: `MV643XX_ETH`, `MVMDIO`, `MVNETA`, `MVNETA_BM_ENABLE`, internal `MVNETA_BM`, `MVPP2`, `MVPP2_PTP`, `PXA168_ETH`, `SKGE`, `SKY2`, and debug toggles.
  - Includes nested Kconfigs for `octeontx2`, `octeon_ep`, `octeon_ep_vf`, `prestera`.
- Dependencies:
  - Selects `PHYLIB`, `PHYLINK`, `PAGE_POOL`, `HWBM`, `GENERIC_ALLOCATOR`, CRC32, depending on driver.
- Integration role:
  - Central configuration surface for legacy PCI NICs, SoC MACs, MDIO bus support, and Marvell switch/NIC families.
- Risks:
  - Dependency combinations are nontrivial, especially `MVNETA_BM` forcing built-in vs module constraints.
- Study notes:
  - Useful for understanding which Marvell drivers share MDIO/PHY infrastructure and which are legacy vs modern.

## `sources/bpf-next/drivers/net/ethernet/marvell/Makefile`
- Purpose: Kbuild object/subdirectory mapping for Marvell Ethernet drivers.
- Important symbols/configuration:
  - Direct object mapping for `mvmdio`, `mv643xx_eth`, `mvneta_bm`, `mvneta`, `pxa168_eth`, `skge`, `sky2`.
  - Directory builds for `mvpp2/`, `octeon_ep/`, `octeon_ep_vf/`, `octeontx2/`, `prestera/`.
- Dependencies:
  - Mirrors Kconfig symbols for conditional builds; some subdirs are unconditional `obj-y`.
- Integration role:
  - Defines compilation layout of the Marvell Ethernet subtree.
- Risks:
  - `obj-y` for several subdirectories means their internal Kbuild files must self-gate correctly.
- Study notes:
  - Pair with `marvell/Kconfig` to understand which drivers are leaf objects versus nested subsystems.
