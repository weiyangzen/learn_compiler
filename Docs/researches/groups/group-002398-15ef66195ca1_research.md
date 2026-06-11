## `sources/bpf-next/drivers/net/ethernet/atheros/atlx/atl2.c`
- Purpose: full PCI Ethernet driver for the Attansic/Atheros L2 fast Ethernet NIC. It owns probe/remove, netdev ops, interrupt handling, DMA ring allocation, PHY/MAC init, suspend/resume, EEPROM/WOL, and ethtool plumbing.
- Important symbols/configuration: `atl2_probe()/atl2_remove()` bind the PCI function; `atl2_open()/atl2_close()/atl2_up()/atl2_down()` manage runtime state; `atl2_configure()` programs descriptor bases, MTU, interrupt timers, MAC/IPG/flow-control registers; `atl2_xmit_frame()`, `atl2_intr_rx()`, and `atl2_intr_tx()` implement the data path; module params are parsed by `atl2_check_options()` into TX memory, RX block count, interrupt moderation, flash vendor, and media type.
- Dependencies: heavily depends on register/bit definitions and structs from `atl2.h` and shared constants from `atlx.h`; uses Linux PCI, DMA-coherent allocation, netdevice, PHY/MII ioctls, ethtool, timers, workqueues, and MSI APIs.
- Integration role: this is the hardware-specific implementation layer for the `atl2` driver, while `atl2.h` provides layout/register definitions and `atlx.h` provides common Attansic constants. It plugs into the kernel through `module_pci_driver(atl2_driver)` and exports behavior through `net_device_ops` and `ethtool_ops`.
- Risks: several visible FIXME-quality areas matter. `atl2_write_eeprom()` is a stub that always returns true, so EEPROM writes are not real; `atl2_read_mac_addr()` falls back to a fixed hardcoded MAC if permanent address recovery fails; RX/TX status structs use C bitfields, which are layout-sensitive; TX path does full packet copies into host ring memory instead of scatter/gather descriptors; some error labels in `atl2_open()` collapse cleanup paths; printk-heavy mismatch diagnostics in `atl2_intr_tx()` suggest fragile ring synchronization.
- Study notes: pay attention to the unusual ring model: TX payload bytes are copied into a circular DMA buffer (`txd_ring`), TX completions are separate status entries (`txs_ring`), and RX buffers are fixed-size 1536-byte in-place descriptors. Link change handling is split between ISR, `link_chg_task`, and `phy_config_timer`, and suspend logic differentiates between magic-packet/link-change wake and full power-save.

## `sources/bpf-next/drivers/net/ethernet/atheros/atlx/atl2.h`
- Purpose: driver-private header for `atl2`, combining MMIO access macros, hardware register definitions, descriptor layouts, adapter/hardware structs, and forward declarations.
- Important symbols/configuration: `ATL2_{READ,WRITE}_REG*` macros abstract MMIO; `struct tx_pkt_header`, `struct tx_pkt_status`, `struct rx_pkt_status`, and `struct rx_desc` define the DMA-visible formats; `struct atl2_hw` carries hardware state/config; `struct atl2_adapter` is the per-netdev software state with timers, work items, DMA regions, and ring pointers.
- Dependencies: includes Linux PCI/netdevice primitives and the shared `atlx.h` constants. Most of `atl2.c` is built directly on the register offsets and bit definitions here.
- Integration role: this header is the contract between the `atl2.c` driver logic and the hardware/ABI surface. It defines the memory/register layout that the implementation assumes for DMA descriptors, MMIO programming, and PHY/EEPROM access.
- Risks: the descriptor structs use packed bitfields without explicit endianness handling, while the file itself already notes they should be replaced by mask/shift helpers. The nested include-guard pattern (`_ATL2_H_`, `_ATL2_HW_H_`, `_ATL2_OSDEP_H_`) is legacy and awkward. Several comments and units are inconsistent or stale.
- Study notes: the adapter keeps host-owned and NIC-owned indices separately (`txd_write_ptr` vs `txd_read_ptr`, `txs_next_clear` vs `txs_write_ptr`), which explains much of the transmit bookkeeping in `atl2.c`. `rxd_ring_size` is a count of 1536-byte buffers, not bytes.

## `sources/bpf-next/drivers/net/ethernet/atheros/atlx/atlx.c`
- Purpose: common helper implementation shared by older Attansic drivers, included directly as a header-like C fragment (`#ifndef ATLX_C` guard plus comment).
- Important symbols/configuration: provides generic `atlx_ioctl()`, `atlx_set_mac()`, link polling/scheduling helpers, multicast filter programming, interrupt mask helpers, VLAN feature fixup, and `atlx_tx_timeout()`.
- Dependencies: depends on an `atl1`/`atlx_adapter` style environment from `atlx.h` and whatever translation unit includes it. It uses generic Linux netdevice, workqueue, and PHY/MII facilities.
- Integration role: this file is a shared logic fragment for Attansic-family drivers, factoring out repeated netdev behaviors that are not specific to a single ASIC. In this subset it is adjacent context, not used by `atl2.c` directly.
- Risks: inclusion-as-source is explicitly called a “temporary hack”; function prototypes refer to `struct atl1_hw`, not `atl2_hw`, so reuse is tightly coupled to another driver family. There are FIXME comments around VLAN IRQ sequencing. Shared logic here can hide hardware-specific assumptions.
- Study notes: compare `atlx_set_multi()`/VLAN helpers with `atl2.c`; the patterns are similar, but `atl2` has its own implementation rather than reusing this file, which suggests divergence between families.

## `sources/bpf-next/drivers/net/ethernet/atheros/atlx/atlx.h`
- Purpose: shared Attansic hardware/common definitions header. It centralizes register offsets, PHY constants, WOL bits, advertisement masks, and SPI flash command metadata used across driver variants.
- Important symbols/configuration: major register map starts here (`REG_MASTER_CTRL`, `REG_MDIO_CTRL`, `REG_MAC_CTRL`, `REG_ISR`, `REG_WOL_CTRL`); PHY constants include `MII_ATLX_PSSR_*`, advertisement flags, and wake flags like `ATLX_WUFC_*`; error codes such as `ATLX_ERR_PHY*` are consumed by `atl2.c`.
- Dependencies: pure definition header; included by `atl2.h` and likely other Attansic-family drivers.
- Integration role: acts as the cross-driver ABI/configuration layer for Attansic devices, allowing per-device headers like `atl2.h` to stay smaller and share MDIO/WOL/PCI/register semantics.
- Risks: this is a dense legacy register header with duplicated concepts (`PCI_REG_COMMAND` appears here and in `atl2.h`), broad scope, and several FIXME remnants. Consumers must know which definitions are actually valid for their chip variant.
- Study notes: many register/bit names used by `atl2.c` come from here, especially power-management, WOL, MDIO, and PHY speed/duplex decode. The SPI flash and VPD definitions are also what make the MAC-address recovery path work.

## `sources/bpf-next/drivers/net/ethernet/broadcom/Kconfig`
- Purpose: Kconfig menu for Broadcom Ethernet drivers, including legacy PCI NICs, SoC MACs, and the `BCMASP` ASP 2.0 platform driver.
- Important symbols/configuration: `NET_VENDOR_BROADCOM` gates the subtree; `BCMASP` is a tristate depending on `ARCH_BRCMSTB || COMPILE_TEST` and `OF`, defaults on for `ARCH_BRCMSTB`, and selects `PHYLIB`, `MDIO_BCM_UNIMAC`, and `PAGE_POOL`.
- Dependencies: expresses build-time dependencies for each driver on PCI, OF, PHYLIB, PTP, HWMON, SR-IOV, etc. `BCMASP`’s selects match what the source visibly uses: phylib, MDIO, page-pool.
- Integration role: build-system entry point for whether the ASP 2.0 sources are compiled at all and what kernel subsystems are automatically pulled in.
- Risks: no code risk, but configuration controls expected feature surface. `BCMASP` being `COMPILE_TEST`-enabled means portability build coverage is intended even off Broadcom STB targets.
- Study notes: the Attansic `atl2` sources are unrelated to this Kconfig file; the manifest mixes two vendor subtrees, so keep Atheros and Broadcom contexts separate.

## `sources/bpf-next/drivers/net/ethernet/broadcom/Makefile`
- Purpose: top-level object list for Broadcom Ethernet drivers.
- Important symbols/configuration: `obj-$(CONFIG_BCMASP) += asp2/` is the relevant line for this subset; other lines map config symbols to driver objects/directories.
- Dependencies: driven entirely by Kconfig symbols.
- Integration role: this is the handoff from `CONFIG_BCMASP` to the ASP 2.0 subdirectory build.
- Risks: none in runtime terms; changes here affect which objects are linked.
- Study notes: the ASP driver is directory-scoped, so internal object composition is delegated to `asp2/Makefile`.

## `sources/bpf-next/drivers/net/ethernet/broadcom/asp2/Makefile`
- Purpose: object composition for the Broadcom ASP 2.0 driver.
- Important symbols/configuration: `bcm-asp-objs := bcmasp.o bcmasp_intf.o bcmasp_ethtool.o` shows the driver is split into core/platform logic, per-interface datapath logic, and ethtool support.
- Dependencies: built only when `CONFIG_BCMASP` is enabled through the parent Makefile/Kconfig.
- Integration role: defines the internal module layout and confirms there are exactly three compilation units in this subset.
- Risks: none beyond build composition.
- Study notes: use this file as the roadmap for reading order: `bcmasp.c` owns probe/shared resources, `bcmasp_intf.c` owns netdev runtime and DMA path, `bcmasp_ethtool.c` owns control-plane/user-visible diagnostics.

## `sources/bpf-next/drivers/net/ethernet/broadcom/asp2/bcmasp.c`
- Purpose: shared/core ASP 2.0 platform driver. It owns probe/remove/PM, top-level interrupt handling, shared filter tables, wake IRQ setup, shared clock control, and platform-version capability selection.
- Important symbols/configuration: `bcmasp_probe()` maps MMIO, enables the clock, requests the main IRQ, populates MDIO children, allocates shared MDA/network filter tables, creates per-port interfaces, and registers netdevs. `bcmasp_isr()` demultiplexes shared interrupt status into RX/TX/PHY handling per interface. `bcmasp_set_pdata()` and `bcmasp_of_match` select SoC-version behavior (`v21`, `v22`, `v30`) such as filter counts, channel offsets, clock-select function, and optional EEE fixup.
- Dependencies: depends on `bcmasp.h`/`bcmasp_intf_defs.h` for register layout and shared structs; on `bcmasp_intf.c` for interface creation/suspend/resume; on platform/OF/clock APIs; on phylib for `phy_mac_interrupt()`.
- Integration role: this is the shared-resource manager above all ports. It abstracts common hardware blocks such as interrupt controller, clocking, RX filters, and wakeup IRQs, while delegating port-specific MAC/DMA details to `bcmasp_intf.c`.
- Risks: filter programming is nontrivial and split across shared arrays with port ownership and paired wake-filter slots; mistakes here can cross-impact multiple interfaces. Shared clock gating is reference-like but not refcounted with an explicit object, so correctness relies on careful bitmask logic. The WoL path mixes MAC wake, PHY wake, and shared IRQ state.
- Study notes: two distinct filter systems exist: MDA filters for address-based receive selection and “network filters” for ethtool wake patterns. Platform data materially changes hardware topology: `v30` reduces filter counts and moves `tx_chan_offset`/`rx_ctrl_offset`.

## `sources/bpf-next/drivers/net/ethernet/broadcom/asp2/bcmasp.h`
- Purpose: primary shared header for the ASP 2.0 driver. It defines MMIO offsets/bitfields, descriptor formats, software state structs, IO accessor macros, packet-offload format, and cross-file APIs.
- Important symbols/configuration: `struct bcmasp_desc` is the DMA descriptor ABI; `struct bcmasp_intf` holds per-port netdev, rings, NAPI, PHY state, stats, and WOL settings; `struct bcmasp_priv` holds shared platform state, filters, clocks, IRQs, and list of interfaces. IO helper macros (`BCMASP_IO_MACRO`, `BCMASP_CORE_IO_MACRO`) generate relaxed read/write accessors for both per-interface and shared blocks.
- Dependencies: pulls in netdevice, phylib, ethtool UAPI, page-pool helpers, and 64-bit IO helpers. It is the glue layer for all three ASP source files.
- Integration role: this header is both the hardware register map and the internal API contract for the whole ASP driver stack.
- Risks: duplicated macro definitions exist in the RX filter block (`ASP_RX_FILTER_MDA_CFG/PAT/MSK` are defined twice). Descriptor flag semantics are documented in comments but require careful attention to bit ownership between RX and TX. Shared arrays (`mda_filters`, `net_filters`) are small fixed resources and a likely source of corner cases.
- Study notes: the driver uses two DMA models simultaneously: descriptor rings (`tx_spb_cpu`, `rx_edpkt_cpu`) and a separate streaming RX ring buffer (`rx_ring_cpu`/`rx_ring_dma`). `struct bcmasp_pkt_offload` is a hardware command header prepended to SKBs for TX checksum/offload.

## `sources/bpf-next/drivers/net/ethernet/broadcom/asp2/bcmasp_ethtool.c`
- Purpose: ethtool control plane for ASP 2.0, including stats, WoL, RX flow classification for wake filters, EEE, and standard MAC/RMON/control stats.
- Important symbols/configuration: `bcmasp_ethtool_ops` exposes the full interface; `bcmasp_gstrings_stats[]` maps exported stat strings to shared RX-control registers or software counters; `bcmasp_set_wol()/bcmasp_get_wol()` merge MAC and PHY wake capabilities; `bcmasp_set_rxnfc()/bcmasp_get_rxnfc()` only support wake-oriented `ethtool_rx_flow_spec` rules.
- Dependencies: depends on `bcmasp.h` and per-interface register accessors from `bcmasp_intf_defs.h`; uses phylib ethtool helpers extensively.
- Integration role: this file is the user-facing configuration/diagnostics bridge. It exposes shared filter infrastructure from `bcmasp.c` and per-port statistics from `bcmasp_intf.c` through standard ethtool entry points.
- Risks: RX flow steering support is intentionally narrow: only `RX_CLS_FLOW_WAKE` rules and a fixed set of flow types are accepted, with programming deferred until suspend. Stats extraction from `struct bcmasp_mib_counters` depends on array order matching struct layout exactly.
- Study notes: wake filters are stored in software first, not written to hardware immediately. The WoL getters/setters intentionally combine PHY and MAC behavior, with the PHY’s SecureOn password taking precedence if supported there.

## `sources/bpf-next/drivers/net/ethernet/broadcom/asp2/bcmasp_intf.c`
- Purpose: per-interface datapath and netdevice implementation for ASP 2.0. It handles open/stop, TX/RX DMA setup, NAPI polling, PHY connect/link adjustment, multicast/unicast filter programming, suspend/resume per netdev, and low-level UMAC/RGMII control.
- Important symbols/configuration: `bcmasp_open()/bcmasp_stop()` manage buffer allocation, clock enable, interface init/deinit, and PHY attachment. `bcmasp_xmit()` builds TX descriptors and optional hardware checksum offload command headers. `bcmasp_rx_poll()` consumes descriptor entries that point into a streaming DMA ring buffer, copies into page-pool-backed SKBs, and GRO-submits them. `bcmasp_adj_link()` synchronizes UMAC speed/duplex/pause bits from phylib.
- Dependencies: depends on shared core helpers from `bcmasp.c`, register maps in `bcmasp.h`/`bcmasp_intf_defs.h`, phylib/fixed-link OF helpers, DMA API, page-pool, NAPI, and checksum helpers.
- Integration role: this is the actual netdev backend for each port created by the platform driver. Shared core sets up interfaces and resources; this file makes each one behave like a Linux Ethernet NIC.
- Risks: RX path copies from the shared DMA ring into fresh SKB memory instead of zero-copy page reuse, so performance depends on copy cost. TX DMA error recovery rewinds local bookkeeping but simply drops the SKB. PHY interface handling includes an explicit quirk that “reverses” some `phy_interface_t` meanings for compatibility, which is easy to misunderstand. Suspend/resume reinitializes the netif with `phy_connect` skipped on resume.
- Study notes: the RX design is unusual: hardware DMAs packet bytes into a contiguous “RBUF_4K” region and emits descriptors containing buffer addresses into that region. Also note the distinction between powering down internal EPHY (`bcmasp_ephy_enable_set`) and disabling external RGMII mode (`bcmasp_rgmii_mode_en_set`).

## `sources/bpf-next/drivers/net/ethernet/broadcom/asp2/bcmasp_intf_defs.h`
- Purpose: per-interface register map and sizing constants for UMAC, RGMII, TX/RX DMA engines, and descriptor/ring geometry used by `bcmasp_intf.c`.
- Important symbols/configuration: defines UMAC registers/counters (`UMC_*`), RGMII control bits, TX SPB and RX EDPKT register blocks, and ring constants `NUM_4K_BUFFERS`, `RING_BUFFER_SIZE`, `DESC_RING_COUNT`, `DESC_SIZE`, `DESC_RING_SIZE`.
- Dependencies: included by the ASP core and ethtool/interface implementation files; relies on generic kernel bit macros.
- Integration role: this file is the hardware-addressing companion to `bcmasp.h`, but scoped to per-port/per-channel blocks rather than shared core blocks.
- Risks: hardware layout is encoded as arithmetic macros over `port` and `channel`, so misuse of interface numbering will directly target wrong MMIO windows. Constants such as `DESC_RING_COUNT` and `RING_BUFFER_SIZE` shape DMA memory footprint and queue depth.
- Study notes: `UMAC2FB_CFG_DEFAULT_EN` explains how the RX path gets packets from UniMAC into the filter/buffer pipeline. `RX_EDPKT_CFG_CFG0_RBUF_4K` plus `RX_EDPKT_CFG_CFG0_EFRM_STUF` match the RX assumptions in `bcmasp_rx_poll()` about 4K streaming buffers and the 2-byte hardware alignment pad.
