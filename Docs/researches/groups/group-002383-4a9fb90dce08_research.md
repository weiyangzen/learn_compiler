## `sources/bpf-next/drivers/net/ethernet/airoha/airoha_eth.h`
- Central internal header for the Airoha FE/QDMA/PPE/NPU Ethernet stack: hardware limits, bitfields, queue/flow entry layouts, driver object graphs, and exported helpers used by the implementation files.
- Important symbols: queue sizing (`AIROHA_NUM_TX_RING`, `AIROHA_NUM_RX_RING`, `RX_DSCP_NUM()`), PPE table geometry (`PPE_SRAM_NUM_ENTRIES`, `PPE_DRAM_NUM_ENTRIES`, `PPE_ENTRY_SIZE`), FE/PSE port enums, FOE entry state/type enums, `airoha_queue`, `airoha_qdma`, `airoha_gdm_port`, `airoha_ppe`, `airoha_eth`, and `airoha_flow_table_entry`.
- Dependencies: Linux net/core, reset, DSA, debugfs, NAPI, page-pool, rhashtable/hlist/list, and `linux/soc/airoha/airoha_offload.h`; register access helpers are abstracted through `airoha_rr/wr/rmw` and FE/QDMA wrapper macros.
- Integration role: defines the ABI between FE datapath, PPE offload management, NPU firmware transport, and per-port netdevices; other Airoha source files rely on these exact layouts for DMA buffers, SRAM/DRAM flow entries, and mailbox payload interpretation.
- Risks/study notes: flexible-array unions and raw hardware table layouts make structure size/packing correctness critical; many bitfield meanings are hardware-defined and cross-file coupled to `airoha_regs.h` and NPU firmware behavior.

## `sources/bpf-next/drivers/net/ethernet/airoha/airoha_npu.c`
- Platform driver for the Airoha NPU: maps registers, loads firmware, boots cores, handles mailbox and watchdog IRQs, and exposes a service API (`npu->ops`) to PPE and WLAN users.
- Important symbols: firmware names and size caps, mailbox register definitions, `airoha_npu_send_msg()`, firmware loaders, PPE-facing helpers (`airoha_npu_ppe_init/deinit`, stats setup, FOE commit), WLAN message helpers, `airoha_npu_get()/put()`, and `airoha_npu_probe()`.
- Dependencies: DT bindings (`airoha,npu`, `firmware-name`, reserved memory names), regmap MMIO, DMA mapping, platform IRQs, firmware loader, workqueues, and struct definitions from `airoha_eth.h`.
- Integration role: sits between kernel drivers and opaque NPU firmware; PPE offload setup in `airoha_ppe.c` is delegated through mailbox RPCs, and WLAN code can reuse reserved-memory and queue/IRQ helpers via exported ops.
- Risks/study notes: mailbox code is hardwired to `core = 0` with a `FIXME`; firmware-name array order and reserved-memory naming are ABI-sensitive; stats setup trusts firmware-returned IO addresses; watchdog dumps are intentionally tiny and only expose PC/SP/LR.

## `sources/bpf-next/drivers/net/ethernet/airoha/airoha_ppe.c`
- Implements PPE flow offload management: FE/PPE hardware initialization, flow rule translation, FOE hash table management, NPU-assisted stats/offload setup, and exported callbacks consumed by the Ethernet driver and offload clients.
- Important symbols: flow-table `rhashtable_params`, `airoha_ppe_hw_init()`, flow mangle helpers, FOE entry preparation/hash/commit paths, `airoha_ppe_flow_offload_replace/destroy/stats()`, `airoha_ppe_check_skb()`, `airoha_ppe_init()/deinit()`, and exported `airoha_ppe_get_dev()/put_dev()`.
- Dependencies: flow dissector / TC flower APIs, IPv4/IPv6 helpers, DSA support, NPU exported API, FE register macros from `airoha_regs.h`, RCU, spinlocks, mutexes, and coherent DMA memory for FOE/stat tables.
- Integration role: translates software flow rules into hardware FOE entries, tracks L2/L3/subflow ownership in software hash tables, mirrors stats between local memory and NPU-shared counters, and updates FE port/CPU port configuration during PPE bring-up.
- Risks/study notes: offload only proceeds after `DEV_STATE_REGISTERED`; entry matching and hash derivation are hardware-specific and fragile; SRAM entry writes depend on polling ACK bits correctly; stats handling rewrites forwarding fields for accounting, so understanding that mutation path is important when debugging unexpected forwarding behavior.

## `sources/bpf-next/drivers/net/ethernet/airoha/airoha_ppe_debugfs.c`
- Debugfs inspection layer for PPE FOE contents, exposing all entries and bound entries in human-readable form.
- Important symbols: `airoha_debugfs_ppe_print_tuple()`, `airoha_ppe_debugfs_foe_show()`, `airoha_ppe_debugfs_foe_all_show()`, `airoha_ppe_debugfs_foe_bind_show()`, and `airoha_ppe_debugfs_init()`.
- Dependencies: `seq_file`, debugfs, PPE entry/type/state layouts from `airoha_eth.h`, and stats retrieval through `airoha_ppe_foe_entry_get_stats()`.
- Integration role: read-only observability aid for the otherwise opaque FOE SRAM/DRAM tables and NPU-backed packet/byte counters.
- Risks/study notes: output reconstructs MAC/IP tuples directly from hardware-formatted entries, so partial/invalid entries may print oddly; it assumes current entry layout variants correctly based on packet type.

## `sources/bpf-next/drivers/net/ethernet/airoha/airoha_regs.h`
- Register and bitfield catalog for Airoha FE, PPE, GDM/CDM, multicast, update memory, QDMA, TRTCM, and descriptor formats.
- Important symbols: FE/PPE/QDMA register bases and masks, interrupt bank macros (`REG_INT_STATUS/ENABLE`, `INT_RX*`, `INT_TX_MASK`), PPE SRAM/DRAM control bits, QDMA descriptor message fields, and `struct airoha_qdma_desc` / `struct airoha_qdma_fwd_desc`.
- Dependencies: only `<linux/types.h>`, but semantically shared by all Airoha implementation files and by the structure/enum definitions in `airoha_eth.h`.
- Integration role: hardware contract layer for MMIO programming and DMA descriptor interpretation; without this file, the rest of the driver has no register-level meaning.
- Risks/study notes: many macros embed nontrivial address selection logic based on queue or PPE index; mistakes here silently corrupt unrelated blocks; descriptor bit definitions are effectively ABI with firmware/hardware engines.

## `sources/bpf-next/drivers/net/ethernet/alacritech/Kconfig`
- Kconfig menu for Alacritech Ethernet support, defining vendor grouping and the `SLICOSS` driver option.
- Important symbols/configuration: `NET_VENDOR_ALACRITECH`, `SLICOSS`, `depends on PCI`, `select CRC32`, and module naming guidance (`slicoss`).
- Dependencies: standard kernel Kconfig plumbing plus PCI availability.
- Integration role: controls whether the legacy Alacritech driver is built and exposed in menuconfig.
- Risks/study notes: no runtime logic here; the key study point is that the driver is PCI-only and depends on CRC32 support for multicast hashing.

## `sources/bpf-next/drivers/net/ethernet/alacritech/Makefile`
- Build glue for the Alacritech directory.
- Important symbols/configuration: `obj-$(CONFIG_SLICOSS) += slicoss.o`.
- Dependencies: `CONFIG_SLICOSS` from Kconfig.
- Integration role: ties the single translation unit into the kernel build when the option is enabled.
- Risks/study notes: none beyond standard kbuild behavior.

## `sources/bpf-next/drivers/net/ethernet/alacritech/slic.h`
- Private header for the Alacritech SLICOSS driver: device IDs, register offsets, status/error bit definitions, firmware names, EEPROM layouts, queue sizes, stats helpers, and main driver structs.
- Important symbols: SLIC register map (`SLIC_REG_*`), IRQ/status bits (`SLIC_ISR_*`), firmware constants, `SLIC_INC_STATS_COUNTER` / `SLIC_GET_STATS_COUNTER`, EEPROM structs for Mojave/Oasis, queue/data structures, and `struct slic_device`.
- Dependencies: PCI, DMA mapping, netdevice, lists, `u64_stats_sync`, and standard Linux type headers.
- Integration role: shared contract between the main driver and hardware; it defines both MMIO accessors and all driver-owned queue/state objects used in `slicoss.c`.
- Risks/study notes: queue lengths are power-of-two by design; EEPROM structs encode on-card layout directly and must match hardware/firmware; the stats macros imply lockless readers and serialized writers.

## `sources/bpf-next/drivers/net/ethernet/alacritech/slicoss.c`
- Full Alacritech PCI Ethernet driver without the card’s acceleration features: firmware loading, EEPROM/MAC discovery, RX/TX/status queue management, interrupt/NAPI processing, link handling, ethtool, and probe/remove.
- Important symbols: queue helpers (`slic_next_queue_idx`, `slic_get_free_*`), UPR queueing for async card requests, RX/TX completion handlers, firmware loaders, EEPROM checksum/validation/read path, `slic_init_iface()`, `slic_open()/close()/xmit()`, and PCI probe/remove.
- Dependencies: `slic.h`, firmware loader, PCI/DMA APIs, NAPI, MII definitions, CRC32, coherent and pool DMA allocations, and ethtool/netdev core.
- Integration role: monolithic network driver for Mojave/Oasis adapters, with internal firmware bootstrapping before normal netdevice registration and runtime queue operation.
- Risks/study notes: firmware format parsing is manual and size-sensitive; RX buffer alignment requirements are strict; UPR completion ordering depends on the software queue mirroring hardware async requests; several init/open paths reload firmware, so failures can happen long before traffic starts.

## `sources/bpf-next/drivers/net/ethernet/allwinner/Kconfig`
- Kconfig menu for Allwinner Ethernet devices, currently exposing the `SUN4I_EMAC` platform driver.
- Important symbols/configuration: `NET_VENDOR_ALLWINNER`, `SUN4I_EMAC`, dependencies on `ARCH_SUNXI` and `OF`, and selects for `CRC32`, `MII`, `PHYLIB`, `MDIO_SUN4I`.
- Dependencies: Sunxi architecture and device tree support.
- Integration role: build-time gate for the A10 EMAC driver and its supporting PHY/MDIO stack.
- Risks/study notes: the vendor menu itself depends on `ARCH_SUNXI`, so the driver is not even visible elsewhere.

## `sources/bpf-next/drivers/net/ethernet/allwinner/Makefile`
- Build glue for the Allwinner Ethernet directory.
- Important symbols/configuration: `obj-$(CONFIG_SUN4I_EMAC) += sun4i-emac.o`.
- Dependencies: `CONFIG_SUN4I_EMAC`.
- Integration role: compiles the single-driver object when enabled.
- Risks/study notes: none.

## `sources/bpf-next/drivers/net/ethernet/allwinner/sun4i-emac.c`
- Platform Ethernet driver for the Allwinner A10 EMAC: MAC/PHY setup, interrupt-driven RX/TX, optional RX DMA path, suspend/resume, and DT-based probe/remove.
- Important symbols: `struct emac_board_info`, link update helpers, MDIO attach/remove, reset/setup/powerup helpers, RX/TX paths (`emac_rx`, `emac_start_xmit`, `emac_tx_done`), optional DMA receive functions, `emac_interrupt`, and platform lifecycle methods.
- Dependencies: `sun4i-emac.h`, clocks, IRQ/OF/MDIO/PHY subsystems, Sunxi SRAM claiming, dmaengine for optional RX assist, and the netdevice core.
- Integration role: manages a relatively simple FIFO-based MAC with phylib for link state, exposing a standard netdevice on Sunxi systems described in DT.
- Risks/study notes: RX path mixes programmed I/O and optional DMA based on packet length; interrupt masking and `emacrx_completed_flag` are used as ad hoc receive serialization; TX uses only two FIFO channels and frees SKBs immediately after copy, so debugging stalls means watching FIFO bookkeeping rather than descriptor rings.

## `sources/bpf-next/drivers/net/ethernet/allwinner/sun4i-emac.h`
- Register and bitfield definitions for the Sun4i EMAC controller.
- Important symbols: core control registers (`EMAC_CTL_REG`, RX/TX regs, interrupt bits), RX header decode macros, MAC configuration fields, MII clock settings, and undocumented magic constants used by the driver.
- Dependencies: none beyond preprocessor use in `sun4i-emac.c`.
- Integration role: hardware contract layer for MMIO programming and RX status decoding.
- Risks/study notes: several values are undocumented or minimally explained, notably `EMAC_UNDOCUMENTED_MAGIC`; correctness depends entirely on matching vendor behavior.

## `sources/bpf-next/drivers/net/ethernet/altera/Kconfig`
- Kconfig entry for the Altera Triple-Speed Ethernet MAC driver.
- Important symbols/configuration: `ALTERA_TSE`, dependencies on `HAS_DMA` and `HAS_IOMEM`, selects `PHYLIB`, `PHYLINK`, `PCS_LYNX`, `MDIO_REGMAP`, `REGMAP_MMIO`, and module name `alteratse`.
- Dependencies: DMA-capable, MMIO-capable platforms with the selected PHY infrastructure available.
- Integration role: enables the modular Altera TSE stack and its PCS/MDIO dependencies.
- Risks/study notes: selecting phylink and lynx PCS indicates newer MAC/PCS integration expectations beyond a minimal legacy netdev driver.

## `sources/bpf-next/drivers/net/ethernet/altera/Makefile`
- Build glue for the Altera TSE driver family.
- Important symbols/configuration: `obj-$(CONFIG_ALTERA_TSE) += altera_tse.o` and the object composition list combining main, ethtool, msgdma, sgdma, and utils translation units.
- Dependencies: `CONFIG_ALTERA_TSE`.
- Integration role: shows the driver is split into DMA-backend-specific helpers plus shared front-end logic.
- Risks/study notes: useful map for where to look next; this subset only includes DMA backend pieces, not the main driver.

## `sources/bpf-next/drivers/net/ethernet/altera/altera_msgdma.c`
- Backend implementation for Altera TSE when using mSGDMA: reset, IRQ control, RX descriptor submission, TX descriptor submission, completion counting, and RX status extraction.
- Important symbols: `msgdma_reset()`, IRQ enable/disable/clear helpers, `msgdma_tx_buffer()`, `msgdma_tx_completions()`, `msgdma_add_rx_desc()`, and `msgdma_rx_status()`.
- Dependencies: shared helpers/types from `altera_utils.h`, `altera_tse.h`, and the descriptor/register definitions in `altera_msgdmahw.h`.
- Integration role: one pluggable DMA engine implementation selected by the higher-level TSE driver to move packet buffers between memory and MAC.
- Risks/study notes: `msgdma_initialize()` and `msgdma_start_rxdma()` are no-ops, so upper layers must not assume active programming there; completion logic infers readiness from CSR fill levels and busy state, which is easy to misread during debugging.

## `sources/bpf-next/drivers/net/ethernet/altera/altera_msgdma.h`
- Public prototype header for the mSGDMA backend.
- Important symbols: function declarations for reset, IRQ control, RX/TX submission/completion, init/uninit, and `msgdma_start_rxdma()`.
- Dependencies: `struct altera_tse_private` and `struct tse_buffer` from shared headers included by users.
- Integration role: abstracts the mSGDMA backend behind a common function surface used by the main driver.
- Risks/study notes: interface symmetry with SGDMA is deliberate; missing state definitions here means the real contract lives in the main TSE private struct.

## `sources/bpf-next/drivers/net/ethernet/altera/altera_msgdmahw.h`
- Hardware definition header for Altera mSGDMA descriptors, CSR/response layouts, and control/status bitfields.
- Important symbols: `struct msgdma_extended_desc`, `struct msgdma_csr`, `struct msgdma_response`, TX/RX descriptor control macros, status/control bit macros, and offset helpers (`msgdma_*offs`).
- Dependencies: relies on common bit macros like `BIT()` and helper macros such as `GET_BIT_VALUE`, presumably from included shared headers in users.
- Integration role: low-level ABI for `altera_msgdma.c` register programming and response parsing.
- Risks/study notes: descriptor commit semantics are explicit: writing `GO` commits the descriptor; the combined TX/RX control macros encode hardware contract details the upper layer should not duplicate.

## `sources/bpf-next/drivers/net/ethernet/altera/altera_sgdma.c`
- Backend implementation for classic SGDMA: descriptor setup, DMA reset, RX/TX queue bookkeeping, descriptor ring kick-off, completion polling, and RX status harvesting.
- Important symbols: `sgdma_initialize()/uninitialize()/reset()`, `sgdma_tx_buffer()`, `sgdma_tx_completions()`, `sgdma_start_rxdma()`, `sgdma_add_rx_desc()`, `sgdma_rx_status()`, plus private helpers for descriptor setup, async read/write, queueing, and busy polling.
- Dependencies: Linux list API plus shared TSE helpers/types from `altera_utils.h`, `altera_tse.h`, and hardware definitions from `altera_sgdmahw.h`.
- Integration role: alternate DMA backend for the same main TSE driver, maintaining software lists of pending TX/RX buffers while using a tiny two-descriptor programmed chain in hardware.
- Risks/study notes: TX path busy-waits up to 100 microseconds; RX restart logic is subtle and tied to descriptor ownership bits plus CSR status; list-backed software queues mean concurrency rules are external and must be respected by callers.

## `sources/bpf-next/drivers/net/ethernet/altera/altera_sgdma.h`
- Public prototype header for the SGDMA backend.
- Important symbols: declarations mirroring the DMA backend API used by the main TSE driver.
- Dependencies: shared private and buffer structs supplied elsewhere.
- Integration role: lets the higher-level driver swap between SGDMA and mSGDMA implementations behind a common interface.
- Risks/study notes: declares `sgdma_status()` but this subset does not show an implementation, so that symbol likely exists in another file or is stale API surface.

## `sources/bpf-next/drivers/net/ethernet/altera/altera_sgdmahw.h`
- Hardware definition header for SGDMA descriptor and CSR layouts plus the associated status/control bits.
- Important symbols: `struct sgdma_descrip`, `struct sgdma_csr`, descriptor status/control bit masks, CSR bit masks, and offset helpers (`sgdma_csroffs`, `sgdma_descroffs`).
- Dependencies: standard integer types and `BIT()` macro availability through including C files.
- Integration role: low-level register/descriptor ABI consumed by `altera_sgdma.c`.
- Risks/study notes: descriptor is `__packed`, so any host-side assumptions about natural alignment are invalid; receive semantics overload descriptor `status` with packet/error reporting and `control` with ownership/EOP behavior, which is central to debugging SGDMA stalls.
