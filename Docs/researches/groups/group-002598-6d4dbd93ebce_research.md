## `sources/bpf-next/drivers/net/ethernet/microsoft/mana/mana_en.c`
- Purpose: core MANA Ethernet datapath and lifecycle driver for netdev bring-up/teardown, queue creation, TX/RX processing, RSS/XDP integration, stats queries, link handling, and auxiliary-device handoff for Ethernet/RDMA services.
- Important symbols/configuration: `mana_open`/`mana_close`/`mana_attach`/`mana_detach` own netdev state transitions; `mana_start_xmit` builds MANA TX OOB/WQEs, handles TSO/checksum/VLAN, DMA maps SKBs, and rings the SQ doorbell; RX side is centered on `mana_create_rxq`, `mana_process_rx_cqe`, `mana_rx_skb`, `mana_poll_rx_cq`; control-plane request helpers are `mana_send_request` and `mana_verify_resp_hdr`; exported integration points include `mana_cfg_vport`, `mana_uncfg_vport`, `mana_create_wq_obj`, `mana_destroy_wq_obj`, `mana_disable_vport_rx`, `mana_get_primary_netdev`.
- Dependencies: heavily coupled to GDMA/MANA abstractions from `<net/mana/...>` for queue creation, request transport, handles, and CQ polling; depends on kernel netdev/NAPI/XDP/page-pool/DMA APIs; debugfs is used extensively for queue and adapter observability.
- Integration role: this is the hub tying firmware-style MANA commands to Linux networking. It exposes `net_device_ops`, allocates per-port TX/RX/CQ/EQ objects, manages PF-specific register/filter flows, schedules link and reset work, and bridges the Ethernet and RDMA auxiliary devices via `add_adev`/`remove_adev` and service work.
- Risks: many correctness boundaries are concurrency- and lifetime-sensitive: `port_is_up` barriers around TX wake/stop, pending SKB queue vs CQ completion ordering, RX buffer ownership across page-pool/XDP reuse paths, and detach/error unwinding after partial queue creation. TX/RX DMA unmap symmetry is subtle, especially for GSO head splitting and mixed pool/non-pool RX buffers. Recovery paths rely on workqueues, fencing, and sometimes PCI FLR.
- Study notes: trace the main happy path as `mana_probe` -> `mana_probe_port` -> `mana_init_port` -> `mana_alloc_queues`; datapath study is best split into TX (`mana_start_xmit` -> CQ completion) and RX (buffer config/prealloc -> `mana_process_rx_cqe` -> XDP/SKB delivery). Separate command/ABI-facing helpers (`mana_query_*`, `mana_set_bw_clamp`, shaper ops) from datapath code.

## `sources/bpf-next/drivers/net/ethernet/microsoft/mana/mana_ethtool.c`
- Purpose: ethtool control/statistics layer for MANA, exposing queue counts, RSS state, coalescing, ring sizes, link settings, and a large set of driver/hardware/PHY counters.
- Important symbols/configuration: static descriptor tables `mana_eth_stats`, `mana_hc_stats`, `mana_phy_stats` define exported stat names by struct offsets; `mana_get_ethtool_stats` snapshots per-queue `u64_stats` and actively refreshes PHY stats via `mana_query_phy_stats`; `mana_set_rxfh`, `mana_set_channels`, `mana_set_ringparam`, and `mana_set_coalesce` all reprogram live hardware by calling back into `mana_config_rss`, `mana_detach`, `mana_attach`, and pre-allocation helpers.
- Dependencies: relies on `struct mana_port_context`/stats layouts from `mana.h`, the queue/ring management exported by `mana_en.c`, and standard ethtool/netlink extack APIs.
- Integration role: user-facing configuration shim over the core driver. It translates ethtool operations into detach/reattach cycles or RSS steering updates and publishes both software-maintained and hardware-polled counters.
- Risks: setter paths mutate live driver state and sometimes stage changes in-memory before reconfiguration, so rollback behavior matters (`mana_set_rxfh` explicitly restores state on failure; ring/channel changes depend on successful detach/attach). `mana_get_ethtool_stats` returns early when the port is down, so tooling may see sparse data.
- Study notes: this file is mostly a thin façade; understanding it requires mapping each setter to the corresponding control path in `mana_en.c`. The stats naming tables are also the ABI surface for userspace scripts.

## `sources/bpf-next/drivers/net/ethernet/microsoft/mana/shm_channel.c`
- Purpose: shared-memory control channel between VF and PF for establishing/tearing down the hardware channel controller (HWC).
- Important symbols/configuration: `union smc_proto_hdr` is the visible wire-format control header; `mana_smc_poll_register` waits for ownership handoff via the last shared-memory dword; `mana_smc_setup_hwc` packs four page-frame addresses plus EQ MSI-X vector into a 256-bit message; `mana_smc_teardown_hwc` sends the destroy message and waits for PF acknowledgment.
- Dependencies: uses MMIO accessors, memory/page macros, and the MANA shared-memory constants/types from `<net/mana/gdma.h>` and `<net/mana/shm_channel.h>`.
- Integration role: low-level ABI/tooling-relevant transport code. It encodes physical queue memory locations into the PF/VF handshake protocol and is likely on the earliest initialization/teardown path before higher-level queue traffic exists.
- Risks: protocol is compact and bitfield-heavy, so layout/endianness assumptions are critical. Timeout handling and the special `SHMEM_VF_RESET_STATE` path are central for reset safety. Address packing assumes page alignment and 52-bit PFN encoding.
- Study notes: the most important thing here is the on-wire/shared-memory layout, not Linux netdev logic. Read the comments around packing; they define the effective hardware ABI.

## `sources/bpf-next/drivers/net/ethernet/moxa/Kconfig`
- Purpose: Kconfig entry point for MOXA ART Ethernet support.
- Important symbols/configuration: `NET_VENDOR_MOXART` is the vendor menu gate; `ARM_MOXART_ETHER` is the actual driver tristate and selects `NET_CORE`.
- Dependencies: only visible build dependencies are `ARM && ARCH_MOXART`; no optional feature knobs are exposed here.
- Integration role: makes the single MOXART platform driver buildable from the vendor submenu.
- Risks: minimal; the main constraint is architecture scoping, so the driver is unavailable outside MOXART ARM platforms.
- Study notes: there is no fine-grained configurability; this file simply gates `moxart_ether.o`.

## `sources/bpf-next/drivers/net/ethernet/moxa/Makefile`
- Purpose: build rule wiring the MOXART Ethernet driver object into the kernel.
- Important symbols/configuration: `obj-$(CONFIG_ARM_MOXART_ETHER) += moxart_ether.o`.
- Dependencies: directly tied to the `ARM_MOXART_ETHER` Kconfig symbol.
- Integration role: single-object compilation unit; no library split.
- Risks: none beyond the all-in-one object structure, which means headers and implementation are tightly coupled.
- Study notes: useful only for locating the driver entrypoint file.

## `sources/bpf-next/drivers/net/ethernet/moxa/moxart_ether.c`
- Purpose: platform Ethernet MAC driver for MOXA ART hardware using descriptor rings, coherent DMA descriptors, interrupt-driven TX completion, and NAPI RX polling.
- Important symbols/configuration: `moxart_mac_open`/`moxart_mac_stop` manage reset/ring setup/enable; `moxart_mac_setup_desc_ring` initializes TX/RX descriptors and RX DMA mappings; `moxart_mac_start_xmit` maps SKB payloads into TX descriptors and kicks `REG_TX_POLL_DEMAND`; `moxart_rx_poll` drains RX descriptors into fresh SKBs; `moxart_mac_interrupt` handles TX done and schedules RX NAPI; `moxart_mac_probe` allocates coherent rings, buffers, IRQ, and registers the netdev.
- Dependencies: depends on platform/OF resource discovery, DMA API, NAPI, and the register/descriptor definitions in `moxart_ether.h`.
- Integration role: complete standalone SoC MAC driver with a simple platform-driver shape and `of_match_table` entry `"moxa,moxart-mac"`.
- Risks: buffer/descriptor ownership is manual and relatively old-style. RX buffers are preallocated and copied into newly allocated SKBs rather than zero-copy. TX completion logic frees all descriptors from `tx_tail` to `tx_head` on `XPKT_OK_INT_STS`, so it assumes hardware completion ordering and no gaps. Multicast hash programming only ORs bits into hardware and visible code does not clear tables before recomputing.
- Study notes: best read alongside the header; descriptor field semantics are defined there. The datapath is simpler than MANA: fixed ring sizes, fixed buffers, no page-pool/XDP, no phylink.

## `sources/bpf-next/drivers/net/ethernet/moxa/moxart_ether.h`
- Purpose: register map, descriptor format constants, ring sizing, and private driver state for the MOXA ART MAC.
- Important symbols/configuration: TX/RX descriptor offsets and bitfields (`TX_DESC*`, `RX_DESC*`), ring geometry (`TX_DESC_NUM`, `RX_DESC_NUM`), MMIO register offsets/bit definitions, and `struct moxart_mac_priv_t` holding coherent ring bases, buffer pointers, DMA mappings, indices, SKB tracking, and locks.
- Dependencies: consumed directly by `moxart_ether.c`; uses kernel types like `dma_addr_t`, `spinlock_t`, and `struct sk_buff`.
- Integration role: this header is the hardware contract for the driver. It also contains compile-time guards ensuring `TX_BUF_SIZE`/`RX_BUF_SIZE` fit descriptor size masks.
- Risks: many driver behaviors are encoded by magic register bits here; misunderstanding `*_OWN`, end-of-ring flags, or buffer size masks would break DMA ownership. `tx_buf[RX_DESC_NUM]` in the private struct appears dimensioned with the RX ring constant rather than `TX_DESC_NUM`; because both are 64 here it works, but it is a maintenance hazard.
- Study notes: treat this as the hardware glossary. It is the fastest way to decode what `moxart_ether.c` writes and polls.

## `sources/bpf-next/drivers/net/ethernet/mscc/Kconfig`
- Purpose: Kconfig menu for Microsemi/Microchip Ethernet switch support, especially the Ocelot switch library and driver.
- Important symbols/configuration: `NET_VENDOR_MICROSEMI` gates the menu; `MSCC_OCELOT_SWITCH_LIB` builds the reusable support library and selects `NET_DEVLINK`, `REGMAP_MMIO`, `PACKING`, `PHYLINK`; `MSCC_OCELOT_SWITCH` builds the actual Ocelot switch driver and selects the library plus `GENERIC_PHY`.
- Dependencies: library depends on `PTP_1588_CLOCK_OPTIONAL`; full driver additionally depends on `BRIDGE`, `NET_SWITCHDEV`, `HAS_IOMEM`, and `OF`.
- Integration role: explicitly separates reusable switch core/library code from the deployable switchdev driver.
- Risks: configuration split matters; code in `ocelot.c` is library-grade and may be reused by DSA or switchdev consumers, not only the standalone driver.
- Study notes: the library/driver split explains the Makefile composition and why `ocelot.c` exports many symbols.

## `sources/bpf-next/drivers/net/ethernet/mscc/Makefile`
- Purpose: object composition for the Ocelot switch library and driver.
- Important symbols/configuration: `mscc_ocelot_switch_lib.o` aggregates the core support files (`ocelot.o`, `ocelot_vcap.o`, PTP/stats/policing/devlink pieces, etc.); `mscc_ocelot.o` aggregates the actual driver-side files (`ocelot_fdma.o`, `ocelot_net.o`, `ocelot_vsc7514.o`); `ocelot_mrp.o` is conditional on `CONFIG_BRIDGE_MRP`.
- Dependencies: mirrors the Kconfig split between `MSCC_OCELOT_SWITCH_LIB` and `MSCC_OCELOT_SWITCH`.
- Integration role: confirms that `ocelot.c` is one core piece of a larger library rather than the full driver.
- Risks: symbol/export boundaries matter because the library is shared across multiple consumers.
- Study notes: use this file to see which adjacent source files likely implement the prototypes/exported helpers referenced by `ocelot.c`.

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot.c`
- Purpose: central Ocelot switch library implementation covering MAC table access, VLAN table management, bridge/LAG/multicast offload state, CPU-port injection/extraction, port MAC/phylink control, mirroring, QoS/DSCP, initialization, and reset.
- Important symbols/configuration: MACT helpers (`ocelot_mact_learn/forget/lookup/flush/dump`) serialize through `mact_lock`; VLAN handling spans `ocelot_port_vlan_filtering`, `ocelot_vlan_add/del`, `ocelot_port_set_pvid`, and the reserved VLAN range starting at `4000`; frame I/O uses `ocelot_xtr_poll_frame`, `ocelot_port_inject_frame`, IFH helpers, and separate `inj_lock`/`xtr_lock`; bridge/LAG/multicast offload is centered on PGID programming plus lists of `ocelot_multicast`, `ocelot_pgid`, and `ocelot_lag_fdb`; init/reset path is `ocelot_reset` -> `ocelot_init` -> `ocelot_init_port`.
- Dependencies: depends on regmap-backed SoC register definitions from `soc/mscc/*`, VCAP/filtering helpers, phylink/PHY APIs, DSA/bridge/switchdev abstractions, and internal ops callbacks in `struct ocelot`.
- Integration role: shared hardware support library for Ocelot-family switches. It owns most hardware programming policy while leaving board-/bus-specific pieces to other files through `ocelot->ops`, per-port wrappers, and exported symbols.
- Risks: this file is concurrency- and state-heavy. Multiple linked software views must stay consistent with hardware tables: VLAN membership list vs REW/ANA registers, PGID allocation vs MDB/FDB entries, logical port IDs vs LAG membership, bridge forwarding masks vs cut-through constraints. The VLAN reclassification workaround for 802.1ad-on-802.1Q ports is subtle but hardware-critical. Many functions modify hardware incrementally and assume roll-forward success rather than transactional rollback.
- Study notes: partition the file by subsystem, not by call order: MACT, VLAN/bridge, extraction/injection, LAG/MDB, QoS/mirroring, then init/reset. The comments around VLAN classification and reserved VLAN usage are especially important because they explain non-obvious hardware/software semantic gaps.

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot.h`
- Purpose: local Ocelot library header declaring helper types, small inline utilities, and cross-file APIs used by the switch library/driver split.
- Important symbols/configuration: constants like `OCELOT_STANDALONE_PVID`, `OCELOT_BUFFER_CELL_SZ`, `OCELOT_PTP_QUEUE_SZ`; helper structs `ocelot_port_tc`, `ocelot_port_private`, `ocelot_pgid`, `ocelot_multicast`; inline `ocelot_reg_to_target_addr` decodes logical register IDs into target/address pairs; prototypes expose MACT, trap, port probing, stats, MM, devlink, and queueing helpers.
- Dependencies: pulls in the SoC register namespaces, phylink, regmap, and the generic `soc/mscc/ocelot.h` definitions that likely contain the main `struct ocelot` and `struct ocelot_port`.
- Integration role: glue header between the generic SoC definitions and this driver’s library implementation. It defines the private extensions and exported internal APIs that other Ocelot source files rely on.
- Risks: the visible types here are list- and refcount-backed shared state for multicast PGIDs and per-port private data; misuse across files would impact hardware table consistency. Many important structures are only forward-used via prototypes, so this header is a dependency concentrator.
- Study notes: read this after `ocelot.c` to understand which concepts are locally owned by the library versus inherited from `soc/mscc/ocelot.h`.
