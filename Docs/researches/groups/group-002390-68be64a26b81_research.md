## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe.h`
- Purpose: master private header for the AMD XGBE 10GbE driver, defining queue/ring sizing, register-facing constants, device capabilities, and nearly all driver-private state/ops types.
- Important symbols/config: descriptor/ring limits (`XGBE_TX_DESC_CNT`, `XGBE_RX_DESC_CNT`), PHY/autoneg enums, RSS/PTP/VXLAN/DCB knobs, `struct xgbe_prv_data`, and the ops tables (`xgbe_hw_if`, `xgbe_phy_if`, `xgbe_desc_if`, `xgbe_i2c_if`) that decouple hardware/version-specific code.
- Dependencies/integration: tightly bound to netdev, phylib, ethtool, PTP, DCB, DMA, NAPI, debugfs, and Linux device model plumbing; other source files will populate these interfaces and operate on `xgbe_prv_data`.
- Risks/study notes: this header is effectively the driver ABI between submodules, so field layout and helper macros are high-impact; `XGBE_GET_DESC_DATA` assumes power-of-two descriptor counts; there is a duplicated `xgbe_get_rx_tstamp` prototype, which is harmless but suggests header drift.

## `sources/bpf-next/drivers/net/ethernet/apm/Kconfig`
- Purpose: top-level vendor menu fan-out for APM Ethernet drivers.
- Important symbols/config: includes `xgene/Kconfig` and `xgene-v2/Kconfig`; no local symbols are declared here.
- Dependencies/integration: this file only controls Kconfig inclusion order for the two APM driver families.
- Risks/study notes: minimal logic here; the real dependency semantics live in the included subdirectories.

## `sources/bpf-next/drivers/net/ethernet/apm/Makefile`
- Purpose: top-level build dispatch for APM Ethernet drivers.
- Important symbols/config: `CONFIG_NET_XGENE` builds `xgene/`, `CONFIG_NET_XGENE_V2` builds `xgene-v2/`.
- Dependencies/integration: ties Kconfig symbols to subdirectory objects.
- Risks/study notes: no functional logic; useful as the entry point for build graph tracing.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/Kconfig`
- Purpose: enables the second-generation X-Gene Ethernet platform driver.
- Important symbols/config: `NET_XGENE_V2` is a tristate gated by `ARCH_XGENE || COMPILE_TEST`; module name is documented as `xgene-enet-v2`.
- Dependencies/integration: narrower than the older X-Gene driver, with no explicit `select PHYLIB` here even though the code uses phylib interfaces.
- Risks/study notes: good signal that this variant is platform-specific and intended to be build-testable outside native hardware.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/Makefile`
- Purpose: object list for the v2 driver.
- Important symbols/config: final module `xgene-enet-v2.o` is built from `main.o`, `mac.o`, `enet.o`, `ring.o`, `mdio.o`, and `ethtool.o`.
- Dependencies/integration: shows the v2 driver is self-contained and much smaller than the older xgene stack.
- Risks/study notes: useful map of subsystem split: port reset/MAC/rings/MDIO/ethtool.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/enet.c`
- Purpose: basic CSR accessors plus port reset/init sequencing for v2 hardware.
- Important symbols/config: `xge_wr_csr`, `xge_rd_csr`, `xge_port_reset`, `xge_port_init`; reset toggles clocks, soft reset, ECC RAM shutdown, and sets coherent shim bits.
- Dependencies/integration: relies on `struct xge_pdata` from `main.h`, register offsets from `enet.h`, and MAC setup via `xge_mac_init`; `main.c` calls these during probe/open.
- Risks/study notes: `xge_port_init` forces `phy_speed = SPEED_1000` before real link resolution; reset polling has a short fixed retry window and treats `0xffffffff` as the only ready value.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/enet.h`
- Purpose: register map and prototypes for v2 port/ECC/link-resume control.
- Important symbols/config: reset/shim/ECC registers (`ENET_CLKEN`, `ENET_SRST`, `BLOCK_MEM_RDY`), coherent bits (`DEVM_ARAUX_COH`, `DEVM_AWAUX_COH`), and link-forcing registers.
- Dependencies/integration: consumed by `enet.c` and transitively by `main.c` through `main.h`.
- Risks/study notes: constants are hardware-contract critical; there is a typo in the trailing include-guard comment, but the guard itself is correct.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/ethtool.c`
- Purpose: implements ethtool identity, link settings, and statistics for the v2 driver.
- Important symbols/config: base stats come from `struct xge_pdata.stats`; extended MAC counters are described by `gstrings_extd_stats` and read via `xge_rd_csr`.
- Dependencies/integration: hooks into phylib for `get/set_link_ksettings`; `xge_set_ethtool_ops` installs the ops table in probe.
- Risks/study notes: `gstrings_extd_stats` is a mutable file-global accumulator, so multiple devices would share counter state; extended counters are blindly accumulated with no masks or wrap handling, unlike the older xgene driver.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/ethtool.h`
- Purpose: declares ethtool stat descriptor structs and MAC statistic register offsets for v2.
- Important symbols/config: `struct xge_gstrings_stats`, `struct xge_gstrings_extd_stats`, and a flat list of hardware stat addresses (`TR64`..`TFRG`).
- Dependencies/integration: used only by `ethtool.c` through `main.h`.
- Risks/study notes: these offsets are part of the MAC stats ABI; any mismatch silently corrupts reported counters.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/mac.c`
- Purpose: v2 MAC reset, speed programming, station address programming, and RX/TX enable control.
- Important symbols/config: `xge_mac_set_speed` programs interface, duplex, async-read wait, RGMII clock select, and FIFO threshold based on `pdata->phy_speed`; `xge_mac_enable/disable` toggle `TX_EN`/`RX_EN`.
- Dependencies/integration: depends on CSR helpers from `enet.c` and bitfield helpers/macros from `mac.h`; called during port init, link adjustment, and open/close.
- Risks/study notes: behavior is only as correct as the bitfield helpers in `mac.h`; default case folds all non-10/100 speeds into 1G handling.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/mac.h`
- Purpose: defines MAC/MMIO offsets and register field helpers for the v2 driver.
- Important symbols/config: MAC register offsets, field positions/lengths, and helper macros `SET_REG_BITS`, `SET_REG_BIT`, `GET_REG_BITS`.
- Dependencies/integration: shared by MAC and MDIO code; `xgene_set_reg_bits`/`xgene_get_reg_bits` are the core pack/unpack helpers.
- Risks/study notes: the helpers use `GENMASK(pos + len, pos)` instead of `GENMASK(pos + len - 1, pos)`, which appears off-by-one and can widen every multi-bit field by one bit; that makes this header a key audit point.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/main.c`
- Purpose: main netdev/platform driver for X-Gene v2, covering probe/remove, rings, IRQ/NAPI, TX/RX path, timeout recovery, and resource discovery.
- Important symbols/config: `xge_probe`, `xge_open`, `xge_close`, `xge_start_xmit`, `xge_rx_poll`, and descriptor-ring lifecycle helpers; enables `NETIF_F_GSO` and `NETIF_F_GRO`.
- Dependencies/integration: integrates platform resources, DMA, phylib/MDIO, CSR helpers, ring helpers, and ethtool; registers a single `platform_driver` for ACPI ID `APMC0D80`.
- Risks/study notes: TX only copies `skb_headlen(skb)` into a fresh coherent buffer and ignores frags/nonlinear payload, which is a poor match for advertised GSO; `xge_start_xmit` uses a `static dma_addr_t`, which is unnecessary shared state; the open error path after `napi_enable`/ring creation does not unwind resources on IRQ request failure.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/main.h`
- Purpose: private v2 driver header tying together resources, stats, private data, and subsystem headers.
- Important symbols/config: `struct xge_resource`, `struct xge_stats`, `struct xge_pdata`, MTU/frame constants, and MDIO setup/removal prototypes.
- Dependencies/integration: includes MAC, ENET, ring, and ethtool headers; all v2 source files use `xge_pdata` as their shared state.
- Risks/study notes: compact compared with the older xgene driver, which makes it a useful orientation file for the v2 design.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/mdio.c`
- Purpose: implements the v2 MDIO bus, PHY attach, and link-adjust callback.
- Important symbols/config: `xge_mdio_read`, `xge_mdio_write`, `xge_mdio_config`, `xge_mdio_remove`, and `xge_adjust_link`; link modes below full-duplex 1G are pruned after attach.
- Dependencies/integration: uses MAC MII management registers from `mac.h`, phylib for bus/device management, and MAC speed/enable helpers when link changes.
- Risks/study notes: `mdio_bus->phy_mask = 0x1` hardcodes probing assumptions; link adjustment only changes MAC state on speed transitions or full link loss, so debugging should focus on PHY events first.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/ring.c`
- Purpose: descriptor-ring initialization plus DMA interrupt mask control for v2.
- Important symbols/config: `xge_setup_desc` builds a circular next-descriptor chain, `xge_update_{tx,rx}_desc_addr` programs ring base addresses, and `xge_intr_{enable,disable}` manage DMA interrupt sources.
- Dependencies/integration: relies on descriptor format from `ring.h` and CSR writes from `enet.c`; called from probe/open and timeout recovery.
- Risks/study notes: assumes power-of-two ring size for index masking; interrupt control is very coarse, with only a combined TX/RX enable mask.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/ring.h`
- Purpose: defines v2 descriptor format, DMA register map, descriptor bit layout, and ring software state.
- Important symbols/config: `struct xge_raw_desc`, `struct pkt_info`, `struct xge_desc_ring`, ring size/count constants, and `SET_BITS`/`GET_BITS` helpers for 64-bit descriptors.
- Dependencies/integration: used by `main.c` and `ring.c` for TX/RX ownership, packet length, and next-pointer encoding.
- Risks/study notes: descriptor field layout is ABI-critical; `SLOT_EMPTY`/`E` encoding drives queue availability semantics and is central to TX/RX correctness.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/Kconfig`
- Purpose: enables the original X-Gene Ethernet driver family.
- Important symbols/config: `NET_XGENE` depends on `ARCH_XGENE || COMPILE_TEST` and selects `PHYLIB`, `MDIO_XGENE`, and `GPIOLIB`; module name is `xgene_enet`.
- Dependencies/integration: unlike v2, this symbol explicitly brings in phylib and the dedicated X-Gene MDIO driver.
- Risks/study notes: the `select` list signals that the older driver supports more PHY/board modes and auxiliary hardware paths.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/Makefile`
- Purpose: object list for the original X-Gene driver.
- Important symbols/config: `xgene-enet.o` is composed of hardware, SGMAC/XGMAC, main, ring2, ethtool, and CLE sources.
- Dependencies/integration: indicates a much larger, multi-mode driver architecture than v2.
- Risks/study notes: there is no separate `mdio.o` listed because MDIO support is split between this driver and the selected `MDIO_XGENE` infrastructure.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_cle.c`
- Purpose: programs the X-Gene classifier/preclassifier tree and RSS tables, mainly for XGMII/10G operation.
- Important symbols/config: converts software node/dbptr descriptions into hardware DRAM images, initializes a hard-coded IPv4 RSS parse tree, fills RSS secret keys/IDT, and exports `xgene_cle3in_ops`.
- Dependencies/integration: uses the CLE register/format definitions from `xgene_enet_cle.h` and is wired in by `xgene_enet_main.c` when `phy_mode == XGMII`.
- Risks/study notes: `xgene_enet_cle_init` stores pointers to stack-allocated `kn` and `dbptr` objects into `pdata->cle.ptree`; setup happens before return, but the persistent pointers become dangling afterward and are unsafe if reused later.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_cle.h`
- Purpose: CLE register map, bit encodings, enums, and software structures for classifier programming.
- Important symbols/config: parser node/branch/dbptr structs, DRAM region enums, command types, RSS sideband/IDT layouts, and `struct xgene_enet_cle`.
- Dependencies/integration: shared contract for `xgene_enet_cle.c` and any hardware-mode setup that programs the classifier.
- Risks/study notes: this is effectively the microcode schema for CLE programming; incorrect bit positions or enum values will misprogram hardware without type-level protection.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_ethtool.c`
- Purpose: ethtool support for the original X-Gene driver, including standard stats, hardware extended stats, link settings, and pause-parameter control.
- Important symbols/config: `gstrings_stats`, `gstrings_extd_stats`, `xgene_get_extd_stats`, and pause handling through `pdata->mac_ops`; link-setting behavior varies by PHY mode.
- Dependencies/integration: pulls MAC statistics via `xgene_enet_rd_stat`, phylib for RGMII/SGMII-managed links, and MAC ops for pause configuration and drop counters.
- Risks/study notes: extended stats include errata compensation and manual subtractions, so interpretation depends on hardware mode and counter behavior; underflow or wrap handling is not obvious in the visible code.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_hw.c`
- Purpose: low-level hardware support for the original X-Gene driver: ring manager programming, indirect MAC/stat/PCS access, MDIO/PHY hookup, GMAC control, and common port ops.
- Important symbols/config: ring setup (`xgene_enet_setup_ring`), indirect accessors (`xgene_enet_wr_mac`, `xgene_enet_rd_mac`, `xgene_enet_rd_stat`), PHY connect/MDIO registration, and exported ops tables `xgene_gmac_ops`, `xgene_gport_ops`, `xgene_ring1_ops`.
- Dependencies/integration: central glue between `xgene_enet_main.c`, phylib, the ring manager, and MAC-specific code; many helpers branch on DT vs ACPI and on `mdio_driver`.
- Risks/study notes: many hardware transactions poll with very short fixed retry counts; flow-control/stat logic includes documented errata workarounds; this file is the key bridge between abstract driver ops and raw register sequences.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_hw.h`
- Purpose: shared hardware register map, bit helpers, descriptor formats, and exported low-level interfaces for the original X-Gene driver.
- Important symbols/config: ring manager registers, MAC/stat indirect access offsets, descriptor layouts (`xgene_enet_raw_desc`, `xgene_enet_raw_desc16`), error enums, ring-owner helpers, and ops externs.
- Dependencies/integration: included by nearly all original-xgene source files; provides the packed-field helper layer used to build descriptors and hardware state.
- Risks/study notes: this header defines the wire format for descriptors and ring configuration; bitfield correctness is essential for both DMA and statistics paths.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_main.c`
- Purpose: main driver for the original X-Gene family, covering resource discovery, ring/buffer-pool creation, NAPI/IRQ, TX/RX data path, probe/remove, and mode-specific ops selection.
- Important symbols/config: `xgene_enet_probe`, `xgene_enet_init_hw`, `xgene_enet_create_desc_rings`, `xgene_enet_process_ring`, and the netdev ops; supports RGMII, SGMII, and XGMII with different MAC/port/ring ops.
- Dependencies/integration: orchestrates everything from `xgene_enet_hw.c`, CLE, ring2, SGMAC/XGMAC, phylib, ACPI/DT properties, and device-managed DMA memory.
- Risks/study notes: several lifetime-sensitive paths are worth audit, especially page-pool DMA bookkeeping, TX scatter-gather cleanup, and the ring-creation logic; `xgene_enet_refill_pagepool` fills `frag_page[]` but does not visibly populate `frag_dma_addr[]`, while teardown uses that array; TX extended-buffer DMA mappings are not obviously unmapped in the completion path.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_main.h`
- Purpose: primary private header for the original X-Gene driver.
- Important symbols/config: queue/ring counts, buffer sizes, ring-number/bufnum defaults per port/gen, `struct xgene_enet_desc_ring`, ops vtables, and `struct xgene_enet_pdata`.
- Dependencies/integration: all original-xgene source files share this state; it also pulls in `xgene_enet_hw.h`, CLE definitions, and ring2 definitions.
- Risks/study notes: the size and breadth of `xgene_enet_pdata` show this is a multi-mode driver with many runtime branches; study this header first to understand how per-mode ops swap behavior.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_ring2.c`
- Purpose: second-generation ring-manager backend for the original X-Gene driver.
- Important symbols/config: programs X2 ring config words, CPU interrupt mailbox addressing, command writes with interrupt clear, and queue coalescing defaults; exports `xgene_ring2_ops`.
- Dependencies/integration: selected in `xgene_enet_setup_ops` when `enet_id != XGENE_ENET1`; shares descriptor and ring abstractions with `xgene_enet_main.c`.
- Risks/study notes: ring setup differs materially from `xgene_ring1_ops`, especially interrupt delivery and config word count, so hardware generation must match the chosen ops table.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_ring2.h`
- Purpose: X2 ring-manager-specific register/bit definitions.
- Important symbols/config: `X2_NUM_RING_CONFIG`, interrupt mailbox size/base, X2 field positions, and the `xgene_ring2_ops` extern.
- Dependencies/integration: used only by the ring2 backend and the main header.
- Risks/study notes: small but ABI-sensitive; misencoded X2 fields would break ring bring-up or interrupts.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_sgmac.c`
- Purpose: SGMII-specific MAC/port implementation for the original X-Gene driver.
- Important symbols/config: SGMII MDIO helpers, autoneg/link polling, speed programming, flow-control setup, and exported ops tables `xgene_sgmac_ops`/`xgene_sgport_ops`.
- Dependencies/integration: selected for `PHY_INTERFACE_MODE_SGMII`; uses common indirect MAC access and ring/port helpers, plus delayed-work link polling when phylib is not driving the link.
- Risks/study notes: autoneg failure is logged but init continues; behavior branches heavily on `enet_id` and `mdio_driver`, so bugs can be mode-specific.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_sgmac.h`
- Purpose: SGMII-specific constants and helper macros.
- Important symbols/config: internal PHY address/registers, link-speed extraction, autoneg/link bits, and exported ops externs.
- Dependencies/integration: consumed by `xgene_enet_sgmac.c` and indirectly by the main driver.
- Risks/study notes: compact map of the internal SGMII PCS/PHY protocol expected by this MAC block.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_xgmac.c`
- Purpose: XGMII/10G MAC and PCS implementation for the original X-Gene driver.
- Important symbols/config: indirect PCS access, XGMAC reset/init, pause control, MSS programming for TSO, GPIO-assisted link detection, and exported `xgene_xgmac_ops`/`xgene_xgport_ops`.
- Dependencies/integration: selected for XGMII mode, pairs with CLE/RSS setup from `xgene_enet_cle.c`, and uses delayed work rather than phylib for link monitoring.
- Risks/study notes: PCS indirect access failures only log and continue; link state can be suppressed by GPIO `rxlos`/`sfp`; `pr_info` in CLE bypass is noisier than the rest of the driver and looks like leftover debug output.

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_xgmac.h`
- Purpose: XGMII/AXGMAC/PCS register map and constants.
- Important symbols/config: AXGMAC config bits, PCS control/reset bits, XG-specific pause thresholds, stats/drop registers, and block offsets for MAC/PCS windows.
- Dependencies/integration: used by `xgene_enet_xgmac.c` and by shared setup code choosing XGMII resources.
- Risks/study notes: these constants define the 10G hardware programming contract and are central when tracing link bring-up or pause/PCS behavior.

## `sources/bpf-next/drivers/net/ethernet/apple/Kconfig`
- Purpose: vendor menu and driver options for legacy Apple Ethernet devices.
- Important symbols/config: `NET_VENDOR_APPLE` gate plus three drivers: `MACE`, `BMAC`, and `MACMACE`; `MACE_AAUI_PORT` adds a default-port policy knob.
- Dependencies/integration: purely Kconfig; depends on old PowerPC/Mac architectures and selects `CRC32` for the affected drivers.
- Risks/study notes: this is legacy-platform configuration only; no direct overlap with the APM/X-Gene code besides sharing the Ethernet driver tree.

## `sources/bpf-next/drivers/net/ethernet/apple/Makefile`
- Purpose: build mapping for legacy Apple Ethernet drivers.
- Important symbols/config: `CONFIG_MACE`, `CONFIG_BMAC`, and `CONFIG_MACMACE` map directly to `mace.o`, `bmac.o`, and `macmace.o`.
- Dependencies/integration: straightforward Kbuild glue for the Apple subtree.
- Risks/study notes: no runtime behavior here; useful only for build surface identification.
