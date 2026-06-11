## `sources/bpf-next/drivers/net/ethernet/agere/et131x.c`
Purpose: full PCI Ethernet driver for Agere/ATT ET1310/ET131x devices. It owns PCI bring-up, EEPROM/MII access, MAC/RXDMA/TXDMA programming, RX/TX rings, NAPI/IRQ handling, multicast filtering, PHY link-state transitions, suspend/resume, and netdev registration.

Important symbols/configuration:
- Core state is `struct et131x_adapter`, which aggregates PCI/netdev/PHY state, locks, DMA rings, packet filters, EEPROM/MAC data, and software stats.
- RX/TX data structures are split into descriptor/ring/control-block types: `fbr_desc`, `pkt_stat_desc`, `rx_status_block`, `fbr_lookup`, `rx_ring`, `tx_desc`, `tcb`, `tx_ring`, `rfd`.
- Bring-up path is `et131x_pci_setup()` -> `et131x_pci_init()` -> MMIO map/reset -> DMA memory alloc -> MDIO bus registration -> PHY probe -> `et131x_adapter_setup()` -> `register_netdev()`.
- Hardware programming is staged: global regs (`et131x_configure_global_regs()`), MAC base config (`et1310_config_mac_regs1()`), RX/TX MAC (`et1310_config_rxmac_regs()`, `et1310_config_txmac_regs()`), DMA rings (`et131x_config_rx_dma_regs()`, `et131x_config_tx_dma_regs()`), MAC stats, then PHY/power setup.
- EEPROM access is via PCI config/LBCIF helpers: `eeprom_wait_ready()`, `eeprom_read()`, `eeprom_write()`, `et131x_init_eeprom()`.
- Link handling is PHY-driven through `et131x_adjust_link()`, with flow control negotiation in `et1310_config_flow_control()` and post-autoneg MAC enable in `et1310_config_mac_regs2()`.

Dependencies:
- Linux PCI, netdev, NAPI, PHYLIB/MDIO, DMA-coherent allocation, skb APIs, ethtool, timer, PM hooks.
- Heavy dependence on register/bitfield layout from `et131x.h`.
- Uses `phy_connect()`, `mdiobus_*()`, `request_irq()`, `dma_alloc_coherent()`, `netif_receive_skb()`, `eth_type_trans()`.

Integration role:
- Exposes a standard `struct net_device` with ethtool support, MDIO bus, runtime link handling, and PCI power-management hooks.
- Splits fast-path work between ISR and NAPI: ISR masks interrupts and schedules NAPI for RX/TX completion, `et131x_poll()` drains RX and TX completions, then re-enables interrupts.
- Implements legacy hardware workarounds: EEPROM rewrite for rev 1, PHY coma mode management, jumbo-frame-dependent memory partitioning, and special RXDMA timer handling by link speed.

Risks:
- `nic_rx_pkts()` drops out on `dev_alloc_skb()` failure without returning the `rfd` to the free list or recycling the hardware buffer; that can leak receive resources and stall RX under memory pressure.
- TX DMA mapping symmetry looks fragile: setup uses both `dma_map_single()` and `skb_frag_dma_map()`, but `free_send_packet()` unmaps every descriptor with `dma_unmap_single()`.
- `eeprom_write()` returns `0` when `eeprom_wait_ready()` fails inside the retry loop, which looks like silent success on error.
- Ring-wrap/index logic is hand-rolled in several places (`add_10bit`, `add_12bit`, `bump_free_buff_ring`, manual PSR wrap fixup); correctness depends on tight coupling to descriptor count assumptions.
- Error recovery is mostly reset/reinit oriented; some interrupt cases log and continue without a clear remediation path.

Study notes:
- Read this file together with `et131x.h`; most logic is register-programming glue over that ABI.
- The driver is organized around hardware blocks: EEPROM/LBCIF, MAC, TXDMA, RXDMA, PHY, then netdev lifecycle.
- The most interesting control-flow joins are `et131x_adjust_link()`, `et131x_isr()`, `et131x_poll()`, `et131x_change_mtu()`, and `et131x_pci_setup()`.

## `sources/bpf-next/drivers/net/ethernet/agere/et131x.h`
Purpose: hardware ABI header for ET131x. It defines driver name, EEPROM/LBCIF constants, bit masks, register block structs, the full MMIO `address_map`, DMA ring index helpers, and PHY-specific register constants.

Important symbols/configuration:
- Global interrupt/reset/power bits: `ET_PM_PHY_SW_COMA`, `ET_PMCSR_INIT`, `ET_INTR_*`, `ET_RESET_ALL`.
- Descriptor/ring index helpers: `ET_DMA12_MASK/WRAP`, `ET_DMA10_MASK/WRAP`, `INDEX12()`, `INDEX10()`.
- Per-block register structs: `global_regs`, `txdma_regs`, `rxdma_regs`, `txmac_regs`, `rxmac_regs`, `mac_regs`, `macstat_regs`, `mmc_regs`.
- MMIO aggregation is `struct address_map`, using large padding arrays to place each block at its hardware offset.
- PHY and MAC control constants cover MII management, duplex/speed, packet filtering, LED programming, flow control, and statistics masks.

Dependencies:
- Used directly by `et131x.c` for every MMIO access and bitfield composition.
- Relies on Linux integer types/macros from kernel headers included by the C file.

Integration role:
- This header is the binding contract between software and device registers; every `readl()`/`writel()` in the driver assumes these layouts and offsets are exact.
- It also documents implicit hardware semantics that the C file builds on, especially for DMA ring wrap bits and PHY control.

Risks:
- `struct address_map` correctness is critical; any packing/alignment mismatch would corrupt MMIO addressing, and there are no visible compile-time assertions here.
- Many masks/offsets are magic hardware values with limited abstraction, so porting or auditing requires constant cross-checking against the datasheet.
- The index helper model assumes fixed ring formats; misuse outside the documented ring sizes would be easy.

Study notes:
- Treat this as the register map/spec summary for the driver.
- The block ordering in `struct address_map` mirrors the initialization sequence in `et131x.c`.
- The PHY section at the end explains many of the opaque register numbers used during link adjustment and LED setup.

## `sources/bpf-next/drivers/net/ethernet/airoha/Kconfig`
Purpose: Kconfig surface for the Airoha Ethernet/NPU drivers.

Important symbols/configuration:
- `NET_VENDOR_AIROHA`: vendor menu gate, enabled on `ARCH_AIROHA` or `COMPILE_TEST`.
- `NET_AIROHA_NPU`: tristate for the Airoha NPU driver; selects `WANT_DEV_COREDUMP` and `REGMAP_MMIO`.
- `NET_AIROHA`: main Ethernet MAC driver; selects `NET_AIROHA_NPU` and `PAGE_POOL`.
- `NET_AIROHA_FLOW_STATS`: optional bool, default `y`, depends on both Ethernet and NPU support.

Dependencies:
- Standard Kconfig dependency/select machinery.
- The Ethernet driver is coupled to the NPU by `select NET_AIROHA_NPU`.

Integration role:
- Controls whether the Airoha objects in the local `Makefile` are built and whether optional flow-stat support is compiled in.

Risks:
- `depends on NET_DSA || !NET_DSA` under `NET_AIROHA` is effectively a tautology, so it documents intent poorly and does not constrain anything.
- `NET_AIROHA` unconditionally selects the NPU support, so the MAC driver cannot be built without that subsystem.

Study notes:
- This tree expects the Ethernet datapath and NPU pieces to be part of one feature set rather than independent options.
- `PAGE_POOL` selection signals the RX path is page-pool based, which matches `airoha_eth.c`.

## `sources/bpf-next/drivers/net/ethernet/airoha/Makefile`
Purpose: object composition for the Airoha Ethernet directory.

Important symbols/configuration:
- `obj-$(CONFIG_NET_AIROHA) += airoha-eth.o`
- `airoha-eth-y := airoha_eth.o airoha_ppe.o`
- `airoha-eth-$(CONFIG_DEBUG_FS) += airoha_ppe_debugfs.o`
- `obj-$(CONFIG_NET_AIROHA_NPU) += airoha_npu.o`

Dependencies:
- Bound directly to the Kconfig symbols above.
- Assumes companion sources `airoha_ppe.*`, `airoha_ppe_debugfs.*`, and `airoha_npu.*` exist elsewhere in the same directory.

Integration role:
- Builds the MAC/PPE path as a composite module/object and the NPU path as a separate one.
- DebugFS support is additive rather than a separate module.

Risks:
- The main Ethernet object is not standalone; it always links in PPE code when `CONFIG_NET_AIROHA` is enabled.
- Build behavior for flow stats is not visible here, so that feature is likely handled inside one of the linked source files.

Study notes:
- The split implies `airoha_eth.c` is the netdev/front-end/QDMA side, while PPE/NPU logic is factored into sibling units.

## `sources/bpf-next/drivers/net/ethernet/airoha/airoha_eth.c`
Purpose: platform Ethernet driver for Airoha SoCs. It initializes FE/QDMA hardware, manages RX/TX rings with NAPI and page_pool, registers one netdev per GDM child node, integrates with PPE offload, DSA metadata, ethtool stats, and TC offloads (ETS, HTB, ingress policing).

Important symbols/configuration:
- Basic MMIO helpers: `airoha_rr()`, `airoha_wr()`, `airoha_rmw()`.
- QDMA IRQ/NAPI core: `airoha_qdma_set_irqmask()`, `airoha_irq_handler()`, RX poll `airoha_qdma_rx_napi_poll()`, TX completion poll `airoha_qdma_tx_napi_poll()`.
- RX path uses page-pool backed descriptor rings: `airoha_qdma_init_rx_queue()`, `airoha_qdma_fill_rx_queue()`, `airoha_qdma_rx_process()`.
- TX path uses descriptor rings plus per-entry bookkeeping lists: `airoha_qdma_init_tx_queue()`, `airoha_dev_xmit()`, `airoha_qdma_cleanup_tx_queue()`.
- FE bring-up/config is centralized in `airoha_fe_init()`, with helpers for VIP rules, PSE queue reservation, VLAN table clearing, forwarding configuration, and loopback setup.
- Netdev lifecycle is `airoha_dev_init/open/stop/change_mtu/start_xmit/get_stats64/set_macaddr/setup_tc`.
- SoC differentiation is data-driven via `struct airoha_eth_soc_data` and per-SoC ops for source-port/VIP mapping (`en7581_soc_data`, `an7583_soc_data`).
- Probe/remove path: `airoha_probe()` allocates global state, resets hardware, initializes FE/QDMA/PPE, creates a dummy threaded-NAPI netdev, allocates per-port netdevs from child DT nodes, then registers them.

Dependencies:
- Platform/of/reset frameworks, page_pool, NAPI, netdev, ethtool, TC offload APIs, DSA metadata, DMA API, and reserved-memory support.
- Strong dependence on unseen local headers `airoha_regs.h` and `airoha_eth.h` for register definitions, structs, constants, and helper macros.
- Calls out to unseen PPE-side functions such as `airoha_ppe_init()`, `airoha_ppe_deinit()`, `airoha_ppe_set_cpu_port()`, `airoha_ppe_setup_tc_block_cb()`, `airoha_ppe_check_skb()`.

Integration role:
- Acts as the front-end datapath driver tying SoC FE/QDMA hardware to Linux networking and to the companion PPE/NPU blocks.
- Uses one shared dummy netdev (`eth->napi_dev`) purely to host threaded NAPI instances for hardware queues.
- Child DT nodes with compatible `"airoha,eth-mac"` become separate `struct net_device` instances backed by shared FE/QDMA state.
- Supports hardware QoS/rate limiting through TC offload:
  - ETS maps to channel scheduler mode/weights.
  - HTB leaf queues allocate extra TX queues and program egress token buckets.
  - ingress `matchall police` programs RX token-bucket metering.
- DSA integration is explicit: RX can attach `metadata_dst`, and TX can translate Mediatek DSA tags into DMA metadata.

Risks:
- `airoha_qdma_init_qos_stats()` appears to configure the second counter by writing `REG_CNTR_CFG(i << 1)` again instead of the `+ 1` slot, which would misprogram QoS statistics if intentional indexing is wrong.
- `airoha_dev_select_queue()` uses `(skb->priority - 1) % AIROHA_NUM_QOS_QUEUES`; priority `0` will map unexpectedly rather than naturally to queue 0.
- RX GDM-port decoding in `airoha_qdma_get_gdm_port()` relies on hard-coded source-port ranges (`0x10...0x14`, `0x2...0x4`), making the mapping brittle if hardware encoding varies.
- Error cleanup is mostly software-side ring teardown; visible code does not show a strong hardware quiesce step before all queue cleanup paths.
- Several hardware configuration paths are dense sequences of magic constants and `FIELD_PREP()` calls; maintainability depends heavily on the unseen register header.

Study notes:
- The file is easiest to read in layers: FE init -> QDMA RX/TX rings -> IRQ/NAPI -> netdev ops -> TC offload -> probe/SoC tables.
- The RX/TX queue code is modern kernel style: page_pool on RX, NAPI-based completions, per-queue locks on TX, and ethtool/TC integration.
- Because many key types/macros live in unseen headers, the most useful local anchors are function families (`airoha_fe_*`, `airoha_qdma_*`, `airoha_dev_*`) and the SoC ops tables near the end.
