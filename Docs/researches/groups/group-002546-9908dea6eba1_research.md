## `sources/bpf-next/drivers/net/ethernet/marvell/sky2.h`
Purpose: hardware contract header for the Marvell Yukon 2 `sky2` driver. It defines PCI/CSR/GMAC/PHY register offsets, bitfields, descriptor formats, ring metadata, per-port/per-device state, and MMIO/PHY/PCI accessor helpers.

Important symbols/configuration: `ETH_JUMBO_MTU`; the large register enums (`pci_dev_reg_*`, `csr_regs`, GMAC/PHY register blocks); descriptor opcodes like `OP_PACKET`, `OP_LARGESEND`, `OP_RXSTAT`; packed DMA-visible layouts `struct sky2_tx_le`, `sky2_rx_le`, `sky2_status_le`; software state containers `struct tx_ring_info`, `rx_ring_info`, `sky2_port`, `sky2_hw`; capability/quirk flags such as `SKY2_HW_NEW_LE`, `SKY2_HW_RSS_BROKEN`, `SKY2_HW_VLAN_BROKEN`.

Dependencies: Linux kernel net/core and DMA types are assumed (`sk_buff`, `net_device`, `pci_dev`, `napi_struct`, `timer_list`, `work_struct`, DMA unmap helper macros, `u64_stats_sync`, MMIO helpers `readl/write*`). This file also assumes companion C code will supply reset/bring-up logic against these symbolic registers.

Integration role: it is effectively the device ABI for the rest of the driver. The inline helpers (`sky2_read*`, `sky2_write*`, `gma_read*`, `sky2_pci_read*`) centralize register access patterns; the descriptor structs and opcode enums define the exact ring format shared with hardware; `sky2_port`/`sky2_hw` are the main runtime objects other source files will pass around.

Risks: many bit definitions intentionally alias the same bit for different chip families, so using the wrong chip/revision path can silently misprogram hardware; macros that compose addresses (`SK_REG`, `Q_ADDR`, `Y2_QADDR`, `RB_ADDR`) must match the correct bank/port; descriptor structs are `__packed` and little-endian, so host-endian misuse would corrupt DMA state; stats helpers retry because 32/64-bit PHY counter reads are not atomic, which signals potential race sensitivity if callers bypass them.

Study notes: read this as a taxonomy of hardware blocks rather than linearly. The most important clusters are MMIO accessors, queue/RAM buffer definitions, GMAC/PHY register sets, and the `sky2_port`/`sky2_hw` structs that show what the actual driver tracks at runtime.

## `sources/bpf-next/drivers/net/ethernet/mediatek/Kconfig`
Purpose: Kconfig entry point for MediaTek Ethernet drivers in this subtree.

Important symbols/configuration: `NET_VENDOR_MEDIATEK` gates the submenu; `NET_MEDIATEK_SOC_WED` auto-enables WED support when the SoC driver is enabled on supported arches; `NET_MEDIATEK_SOC` builds the main SoC Gigabit Ethernet driver; `NET_MEDIATEK_STAR_EMAC` builds the separate STAR MAC driver. `NET_MEDIATEK_SOC` selects infrastructure the driver code clearly relies on: `PHYLINK`, `DIMLIB`, `PAGE_POOL`, `PCS_MTK_LYNXI`, `REGMAP_MMIO`, `GENERIC_ALLOCATOR`, etc.

Dependencies: architecture gating is explicit (`ARCH_MEDIATEK`, `ARCH_AIROHA`, `SOC_MT7621`, `SOC_MT7620`, `COMPILE_TEST`). The main driver has `depends on NET_DSA || !NET_DSA`, which is tautological in isolation and therefore does not actually constrain build visibility.

Integration role: this file determines whether the objects in the Makefile are built and ensures required subsystems are selected before `mtk_eth_soc.c` and friends compile.

Risks: the tautological `NET_DSA || !NET_DSA` line is easy to misread as a real dependency; `NET_MEDIATEK_SOC_WED` is `def_bool NET_MEDIATEK_SOC != n`, so WED support follows the main driver automatically rather than being an independently prompted option.

Study notes: the `select`s map closely to visible code paths: phylink integration, page-pool/XDP RX handling, regmap-based syscon access, Lynxi PCS handling, and SRAM allocation via generic allocator.

## `sources/bpf-next/drivers/net/ethernet/mediatek/Makefile`
Purpose: object composition for MediaTek Ethernet drivers.

Important symbols/configuration: `mtk_eth.o` is the aggregate object for `CONFIG_NET_MEDIATEK_SOC`, built from `mtk_eth_soc.o`, `mtk_eth_path.o`, `mtk_ppe.o`, `mtk_ppe_debugfs.o`, and `mtk_ppe_offload.o`; WED adds `mtk_wed.o`, `mtk_wed_mcu.o`, `mtk_wed_wo.o`, plus `mtk_wed_debugfs.o` under `CONFIG_DEBUG_FS`; `mtk_wed_ops.o` is built directly under `CONFIG_NET_MEDIATEK_SOC_WED`; `mtk_star_emac.o` is independent under `CONFIG_NET_MEDIATEK_STAR_EMAC`.

Dependencies: tightly coupled to the Kconfig symbols above. The WED split shows that some WED-facing code is linked into `mtk_eth.o`, while `mtk_wed_ops.o` is emitted separately.

Integration role: this is the build graph for the MediaTek networking subset. It shows that `mtk_eth_path.c` is a support library consumed by the main SoC driver, and that PPE/offload and WED are first-class parts of the MediaTek Ethernet stack rather than optional leaf utilities.

Risks: mixed linkage for WED (`mtk_eth-*` plus standalone `obj-$(CONFIG_NET_MEDIATEK_SOC_WED)`) means symbol ownership and init ordering matter; changing Kconfig without matching Makefile updates could easily leave dead references or unbuilt helpers.

Study notes: when tracing runtime behavior from `mtk_eth_soc.c`, assume path setup, PPE offload, and optionally WED are part of the same driver image whenever `CONFIG_NET_MEDIATEK_SOC` is enabled.

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_eth_path.c`
Purpose: SoC-specific path fabric/mux configuration library for connecting a GMAC/GDM to the correct PHY or switch endpoint.

Important symbols/configuration: `struct mtk_eth_muxc` models one mux capability with a capability bit and `set_path` callback; `mtk_eth_path_name()` provides debug names for path IDs; per-mux setters update syscon/MMIO state for concrete routes such as `GMAC1/2 -> SGMII`, `GMAC2 -> GEPHY`, `GMAC2 -> 2.5G PHY`, `GDM1 -> ESW`. The dispatch table `mtk_eth_muxc[]` ties SoC capability bits like `MTK_ETH_MUX_GMAC12_TO_GEPHY_SGMII` to implementations.

Dependencies: depends on `mtk_eth_soc.h` for path IDs, capability bits, register constants, `mtk_is_netsys_v3_or_greater()`, `MTK_HAS_CAPS()`, and `mtk_m32()`. It also depends on regmap-backed syscon handles `eth->ethsys` and `eth->infra`.

Integration role: `mtk_eth_soc.c` calls `mtk_gmac_*_path_setup()` from phylink `.mac_config` before programming MAC mode. This file is therefore the bridge between abstract phylink interface mode changes and SoC routing hardware.

Risks: several setters always return `0` even when `updated` is false, so unsupported path/mux combinations can be silently ignored unless the top-level capability check catches them; `set_mux_gmac1_gmac2_to_sgmii_rgmii()` compares against `MTK_GMAC1_RGMII` / `MTK_GMAC2_RGMII` while the rest of the file uses `MTK_ETH_PATH_*` identifiers, which is a visible correctness risk if those names are not equivalent in the header; some setters use read-modify-write on shared syscon registers, so ordering with other path changes matters.

Study notes: the important abstraction is “path capability bit” vs “mux capability bit”. A path like `MTK_ETH_PATH_GMAC2_SGMII` is the requested end-to-end route; each SoC may need multiple mux callbacks to realize it.

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_eth_soc.c`
Purpose: main MediaTek SoC Ethernet driver implementation. It covers SoC descriptor tables, MDIO access, phylink MAC operations, DMA ring management, RX/TX/NAPI paths, XDP/page-pool support, HW LRO, interrupt handling, reset/recovery, probe/remove, and SoC match data.

Important symbols/configuration: `struct mtk_reg_map` instances (`mtk_reg_map`, `mt7628_reg_map`, `mt7986_reg_map`, `mt7988_reg_map`) abstract per-SoC register layout; `mtk_phylink_ops` and `rt5350_phylink_ops` define MAC behavior; DMA helpers (`mtk_tx_set_dma_desc_v1/v2`, `mtk_tx_map`, `mtk_poll_rx`, `mtk_poll_tx_*`) implement the packet path; `mtk_xdp_*` and page-pool helpers add XDP fast path; `mtk_hw_init`, `mtk_dma_init`, `mtk_pending_work`, and `mtk_hw_check_dma_hang` are the key bring-up/recovery logic; SoC descriptors (`mt7621_data`, `mt7988_data`, etc.) encode capabilities, descriptor sizes, IRQ masks, PPE count, and buffer limits.

Dependencies: heavy kernel networking integration is visible: phylink, phylib/MDIO, regmap/syscon, NAPI, page_pool, XDP, DIM, DSA, metadata dst, runtime PM, clocks, reset control, genalloc SRAM, ethtool, workqueues, and the local WED/PPE modules (`mtk_wed.h`, `mtk_ppe_*`). `mtk_eth_path.c` is invoked from `.mac_config` to realize interface routing.

Integration role: this is the central driver body. Probe wires syscon handles, clocks, IRQs, SGMII PCS, optional SRAM/WED/PPE, then creates one netdev per MAC child node. Open/stop coordinate shared DMA engine lifetime across multiple MAC netdevs. The SoC data tables at the bottom are the compatibility layer that keeps most logic generic.

Risks: the driver multiplexes multiple MACs over shared DMA rings, so state transitions (`dma_refcnt`, queue stop/wake, reset paths) are concurrency-sensitive; reset handling is complex and touches PPE/WED/DSA/PHY state, so partial failure can strand devices mid-recovery; RX/TX descriptor formats vary by netsys generation, and wrong `desc_size`/bitfield pairing would corrupt DMA; XDP is intentionally disabled with HW LRO and with oversize MTU, indicating incompatible fast paths; several teardown paths allocate multiple resources incrementally, so error unwinding correctness is critical.

Study notes: the best reading order is probe/SoC tables first, then phylink `.mac_config`, then DMA ring alloc/free, then RX/TX datapaths, then reset monitor/recovery. The SoC capability flags drive nearly every branch, so understanding `eth->soc->caps`, `version`, and the per-generation register maps is essential.
