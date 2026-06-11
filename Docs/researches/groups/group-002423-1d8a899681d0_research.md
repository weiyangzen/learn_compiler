## `sources/bpf-next/drivers/net/ethernet/calxeda/xgmac.c`
- Purpose: platform `net_device` driver for Calxeda 10G XGMAC MAC/DMA, implementing probe/open/stop, RX/TX rings, NAPI polling, ethtool, WoL, suspend/resume, and MAC/filter programming.
- Important symbols: dense MMIO register map (`XGMAC_*`, `DMA_*`), descriptor format `struct xgmac_dma_desc`, private state `struct xgmac_priv`, ring helpers (`dma_ring_incr/space/cnt`), descriptor helpers (`desc_*`), and feature limits like `DMA_RX_RING_SZ`, `DMA_TX_RING_SZ`, `XGMAC_MAX_MTU`.
- Dependencies: Linux net core (`net_device_ops`, NAPI, skb APIs), DMA mapping/coherent allocation, platform bus, ethtool, PM/WoL, interrupt APIs, CRC32 for multicast hash, and MMIO accessors.
- Integration role: binds via DT compatible `"calxeda,hb-xgmac"`, allocates coherent descriptor rings, programs MAC/DMA registers, exposes checksum offload/SG/highdma if hardware advertises them, and maps hardware MMC counters into `rtnl_link_stats64`/ethtool stats.
- Risks: RX path assumes every frame fits a single descriptor and drops multi-buffer packets; several reset/flush paths spin in polling loops; queue wake/stop depends on memory barriers and ring accounting correctness; PM/WoL uses a separate PMT IRQ and partially different suspend path; multicast/unicast filter programming is split between perfect filtering and CRC-hash fallback.
- Study notes: trace `xgmac_probe -> xgmac_open -> xgmac_hw_init/xgmac_dma_desc_rings_init`, then the fast paths `xgmac_xmit`, `xgmac_tx_complete`, `xgmac_rx`, `xgmac_interrupt/xgmac_poll`; descriptor ownership transitions are central to understanding correctness.

## `sources/bpf-next/drivers/net/ethernet/cavium/Kconfig`
- Purpose: Kconfig menu for Cavium Ethernet drivers and shared support blocks.
- Important symbols: top-level vendor gate `NET_VENDOR_CAVIUM`; functional drivers `THUNDER_NIC_PF/VF/BGX/RGX`, `LIQUIDIO`, `LIQUIDIO_VF`, `OCTEON_MGMT_ETHERNET`; shared service `CAVIUM_PTP`; internal aggregation symbol `LIQUIDIO_CORE`.
- Dependencies/configuration: mostly `64BIT && PCI`; `THUNDER_NIC_*` select PHY/MDIO pieces; `LIQUIDIO` selects `CRC32`, `FW_LOADER`, `NET_DEVLINK`, and `LIQUIDIO_CORE`; `CAVIUM_PTP` depends on `PTP_1588_CLOCK`.
- Integration role: defines build-time feature graph and shared selections so hardware-specific drivers can rely on common blocks such as PTP or LiquidIO core objects.
- Risks: `LIQUIDIO` redundantly lists `depends on 64BIT && PCI` and `depends on PCI`; `THUNDER_NIC_VF` only `imply`s `CAVIUM_PTP`, so timestamp support may be absent at runtime even if consumers expect it.
- Study notes: read with the Makefiles to see which directories/objects are gated by each symbol.

## `sources/bpf-next/drivers/net/ethernet/cavium/Makefile`
- Purpose: vendor-level build dispatcher for Cavium Ethernet subdirectories.
- Important symbols: unconditional inclusion of `common/`, `thunder/`, `liquidio/`, and `octeon/` under `CONFIG_NET_VENDOR_CAVIUM`.
- Dependencies: relies on each subdirectory Makefile to further gate concrete objects.
- Integration role: ensures the vendor subtree participates in the kernel build once the vendor menu is enabled.
- Risks: build inclusion is broad; unwanted code is avoided only by lower-level `obj-$(CONFIG_...)` guards.
- Study notes: this file is only orchestration; actual driver composition is in subdirectory Makefiles.

## `sources/bpf-next/drivers/net/ethernet/cavium/common/Makefile`
- Purpose: builds Cavium shared/common Ethernet support.
- Important symbols: `obj-$(CONFIG_CAVIUM_PTP) += cavium_ptp.o`.
- Dependencies: tied directly to the `CAVIUM_PTP` Kconfig symbol.
- Integration role: exposes the common PTP PCI driver to other Cavium NIC drivers.
- Risks: none in the file itself; all coupling is via symbol reachability.
- Study notes: minimal but important for understanding why `cavium_ptp.h` provides `IS_REACHABLE(CONFIG_CAVIUM_PTP)` stubs.

## `sources/bpf-next/drivers/net/ethernet/cavium/common/cavium_ptp.c`
- Purpose: PCI driver for Cavium hardware PTP clock, exporting a shared clock service to other drivers.
- Important symbols: device IDs for PTP/RST devices, register offsets (`PTP_CLOCK_*`, `RST_BOOT`), `ptp_cavium_clock_get()`, exported `cavium_ptp_get/put()`, and the `ptp_clock_info` callbacks `adjfine/adjtime/gettime/settime/enable`.
- Dependencies: PCI core, PTP kernel API, `cyclecounter`/`timecounter`, 64-bit MMIO (`readq/writeq`), and the companion header `cavium_ptp.h`.
- Integration role: probes the PTP coprocessor, enables hardware timekeeping, computes compensation from the reset block’s boot multiplier, registers a Linux PTP clock, and lets network drivers translate device timestamps with shared timecounter state.
- Risks: probe intentionally returns success even on initialization failure and stores `ERR_PTR(err)` in driver data so `cavium_ptp_get()` can distinguish “failed probe” from “not yet probed”; this is subtle and easy to misuse. Clock-rate discovery falls back to `CLOCK_BASE_RATE * 16` if the reset device is missing. `adjfine()` depends on fixed-point arithmetic staying in range.
- Study notes: understand `timecounter` usage first; then follow `cavium_ptp_probe()` and see how exported getters hand a refcounted `pci_dev`-backed service to other modules.

## `sources/bpf-next/drivers/net/ethernet/cavium/common/cavium_ptp.h`
- Purpose: shared API and state definition for the Cavium PTP clock service.
- Important symbols: `struct cavium_ptp` with PCI device, spinlock, cycle/time counters, MMIO base, clock rate, and registered `ptp_clock`; inline helpers `cavium_ptp_tstamp2time()` and `cavium_ptp_clock_index()`.
- Dependencies: `ptp_clock_kernel.h`, `timecounter.h`, and `CONFIG_CAVIUM_PTP` reachability.
- Integration role: gives other drivers a small, lock-safe interface for borrowing the shared PTP service without hard-linking to implementation details.
- Risks: consumers must pair `cavium_ptp_get()`/`cavium_ptp_put()` correctly; stubbed-out non-PTP versions silently return `ERR_PTR(-ENODEV)`, `0`, or `-1`, so callers must handle disabled-config cases explicitly.
- Study notes: the `IS_REACHABLE()` split is important when a NIC driver can be built-in or modular independently of the PTP module.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/Makefile`
- Purpose: assembles LiquidIO core and PF/VF front-end modules.
- Important symbols: `liquidio-core.o` aggregation list, `liquidio.o` for PF/main driver pieces, and `liquidio_vf.o` for VF-specific frontend.
- Dependencies: `CONFIG_LIQUIDIO_CORE`, `CONFIG_LIQUIDIO`, and `CONFIG_LIQUIDIO_VF`.
- Integration role: shows layering: shared device/queue/mailbox logic in `liquidio-core`, PF network driver entrypoints in `liquidio`, VF entrypoint in `liquidio_vf`.
- Risks: coupling is broad inside `liquidio-core`; ABI changes in common structs affect many objects.
- Study notes: this file is the best quick map of major LiquidIO subsystems.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn23xx_pf_device.c`
- Purpose: CN23xx Physical Function hardware backend for LiquidIO, covering reset, queue programming, interrupts, SR-IOV/PF-VF mailboxing, BAR1 mapping, and firmware/VF coordination.
- Important symbols: PF setup entry `setup_cn23xx_octeon_pf_device()`, queue/global register setup (`cn23xx_pf_setup_global_input_regs/output_regs`), mailbox support (`cn23xx_setup_pf_mbox`, `cn23xx_pf_mbox_thread`), interrupt handlers (`cn23xx_interrupt_handler`, `cn23xx_pf_msix_interrupt_handler`), SR-IOV sizing `cn23xx_sriov_config()`, and VF control helpers `cn23xx_tell_vf_its_macaddr_changed()` / `cn23xx_get_vf_stats()`.
- Dependencies: LiquidIO core types/functions (`octeon_device`, queue structs, mailbox helpers, config macros), CN23xx PF register definitions, PCI config/MMIO, workqueues/delayed work, SR-IOV compile option, and kernel timing primitives.
- Integration role: fills `oct->fn_list` with CN23xx PF-specific operations so higher-level LiquidIO code can stay chip-agnostic; also computes PF/VF ring layout and mailbox semantics used by VFs and firmware.
- Risks: many hardware-reset paths rely on polling loops and specific revision behavior; queue reset code reuses a single `loop` counter across iterations in some paths; mailbox handling differs materially before/after rev 1.1; `cn23xx_get_pf_num()` has a fallback path for broken virtual environments and can still fail to determine PF number; `cn23xx_get_vf_stats()` uses timeout polling and cancels mailbox request on failure.
- Study notes: start with `setup_cn23xx_octeon_pf_device()` to see the function-pointer contract, then read `cn23xx_sriov_config()`, register setup, interrupt paths, and finally mailbox/VF utility routines.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn23xx_pf_device.h`
- Purpose: PF-facing declarations for CN23xx LiquidIO support.
- Important symbols: `struct octeon_cn23xx_pf` with interrupt register pointers/mask/config, `struct oct_vf_stats`, and exported setup/helper prototypes.
- Dependencies: `cn23xx_pf_regs.h` plus core LiquidIO types declared elsewhere.
- Integration role: defines the chip-private state stored in `oct->chip` and the outward API used by the rest of LiquidIO.
- Risks: header exposes several helpers tied to mailbox/SR-IOV assumptions; `cn23xx_get_vf_stats()` parameter name `ifidx` in prototype mismatches `vfidx` in implementation, harmless but noisy for readers.
- Study notes: use this as the small index before diving into the larger `.c` and register header.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn23xx_pf_regs.h`
- Purpose: CN23xx PF register map and bitfield definitions for PCI config, SLI queues, mailboxes, interrupts, BAR1 windows, DPI, and reset blocks.
- Important symbols: queue-register address macros (`CN23XX_SLI_IQ_*`, `CN23XX_SLI_OQ_*`), packet control masks, mailbox offsets, interrupt masks (`CN23XX_INTR_*`), BAR1 index macros, and reset/DPI absolute addresses.
- Dependencies: consumed directly by CN23xx PF backend; many macros depend on core kernel `BIT/BIT_ULL`.
- Integration role: acts as the hardware ABI layer between PF code and device MMIO/config space.
- Risks: correctness depends entirely on these constants. There is an apparent typo in `CN23XX_INTR_PCIE_DATA`, which references `CN23XX_INTR_PKT_DAT` instead of `CN23XX_INTR_PKT_DATA`; if compiled as-is, this would break. The header mixes BAR-relative offsets and absolute core addresses, so callers must know which access path they are using.
- Study notes: separate the register groups mentally: PCI config, BAR0 SLI queues, mailbox, interrupt summary/enable, BAR1 translation, DPI, and RST.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn23xx_vf_device.c`
- Purpose: CN23xx Virtual Function hardware backend for LiquidIO, handling VF-local queue setup, mailbox handshake with PF, interrupts, and VF-specific enable/disable flows.
- Important symbols: `cn23xx_setup_octeon_vf_device()`, PF/VF handshake `cn23xx_octeon_pfvf_handshake()`, VF FLR request `cn23xx_vf_ask_pf_to_do_flr()`, VF mailbox setup/thread, and VF MSI-X handler `cn23xx_vf_msix_interrupt_handler()`.
- Dependencies: LiquidIO core abstractions, VF register header, mailbox framework, config macros, and PF-provided handshake data in `oct->pfvf_hsword`.
- Integration role: fills the same `oct->fn_list` contract as PF code, but for VF-visible BAR0 registers and PF-mediated control. It also enforces driver major-version compatibility with the PF during handshake.
- Risks: VF queue-reset/setup is sensitive to PF-provided `rings_per_vf`; handshake waits by polling `atomic_t status`; version mismatch hard-fails the VF. Interrupt enable/disable code programs per-queue thresholds directly and assumes queue counts match `num_oqs`.
- Study notes: read `cn23xx_octeon_pfvf_handshake()` early; it explains how the VF learns `pkind`, coprocessor ticks, and compatibility constraints from the PF.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn23xx_vf_device.h`
- Purpose: public declarations for CN23xx VF backend.
- Important symbols: `struct octeon_cn23xx_vf`, mailbox constants `BUSY_READING_REG_VF_LOOP_COUNT` and `CN23XX_MAILBOX_MSGPARAM_SIZE`, plus setup/handshake/FLR/tick helper prototypes.
- Dependencies: `cn23xx_vf_regs.h` and LiquidIO core types.
- Integration role: defines VF chip-private config pointer and the narrow API consumed by upper layers.
- Risks: small header, but its constants materially affect timeout/poll behavior and mailbox parameter sizing.
- Study notes: pair with the VF `.c` to see how PF handshake payload size is bounded.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn23xx_vf_regs.h`
- Purpose: VF-visible CN23xx register map and masks for queue control, mailbox, interrupt, and a few absolute MIO/RST addresses.
- Important symbols: VF-prefixed queue macros (`CN23XX_VF_SLI_IQ_*`, `CN23XX_VF_SLI_OQ_*`), shared packet control masks, mailbox signal offsets, and interrupt bits (`CN23XX_INTR_PO_INT/PI_INT/MBOX_INT`).
- Dependencies: used by the VF backend; shares many bit semantics with PF but different BAR-relative register layout names.
- Integration role: captures the VF hardware ABI that must align with PF-programmed resources such as `RPVF`, PF/VF numbers, and mailbox signaling.
- Risks: like the PF register header, it mixes relative BAR offsets with absolute MIO/RST addresses; misuse of access method would be easy. Several masks are duplicated from PF headers, so divergence risk exists if one side changes.
- Study notes: compare alongside `cn23xx_pf_regs.h` to see which registers are writable by VF versus PF-only.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn66xx_device.c`
- Purpose: shared CN6xxx/CN66xx LiquidIO backend with CN66xx-specific queue/backpressure behavior layered on top.
- Important symbols: setup entry `lio_setup_cn66xx_octeon_device()`, reset and PCIe tuning (`lio_cn6xxx_soft_reset`, `lio_cn6xxx_setup_pcie_mps/mrrs`), global input/output register programming, IQ/OQ setup, interrupt processing `lio_cn6xxx_process_interrupt_regs()`, BAR1 helpers, queue enable/disable, and config validator `lio_validate_cn6xxx_config_info()`.
- Dependencies: LiquidIO core types/helpers, CN66xx register header, PCI config/MMIO, config macros, and driver queue abstractions.
- Integration role: provides the generic function-pointer implementation used by CN66xx and reused heavily by CN68xx; translates chip configuration into hardware register programming and interrupt servicing.
- Risks: queue shutdown/reset paths poll and sleep on hardware bits; interrupt handler disables per-DROQ interrupts under a spinlock when in poll mode; config validation is strict and driver setup fails if queue/time parameters are out of bounds; shared code assumes CN6xxx register semantics across device variants.
- Study notes: read `lio_setup_cn66xx_octeon_device()` as the contract map, then `lio_cn6xxx_setup_device_regs()` and `lio_cn6xxx_process_interrupt_regs()` for the main bring-up/runtime behavior.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn66xx_device.h`
- Purpose: declarations for CN6xxx/CN66xx backend logic.
- Important symbols: `struct octeon_cn6xxx`, PCIe MPS/MRRS enums, and prototypes for reset/setup/interrupt/queue/BAR1/config helpers.
- Dependencies: core LiquidIO queue/register-list types, though declared elsewhere.
- Integration role: establishes the reusable CN6xxx backend API used by both CN66xx and CN68xx sources.
- Risks: many functions are shared across variants, so assumptions in the header are intentionally broad and variant-specific caveats live only in implementation.
- Study notes: the header is effectively the interface contract for the CN6xxx family support layer.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn66xx_regs.h`
- Purpose: register and bitfield definitions for CN66xx/CN6xxx hardware blocks: PCIe config, SLI windows, IQ/OQ registers, DMA counters, interrupts, BAR1, DPI, CIU, MIO, and LMC.
- Important symbols: `CN6XXX_SLI_*` queue/interrupt macros, `CN6XXX_INTR_*` masks, BAR1 register mapping macros, and absolute addresses like `CN6XXX_CIU_SOFT_RST` and `CN6XXX_MIO_RST_BOOT`.
- Dependencies: foundational header for CN66xx and CN68xx backends.
- Integration role: hardware ABI layer for queue layout, interrupt semantics, PCIe tuning, and reset/timebase access.
- Risks: very large macro surface; many helpers depend on callers knowing whether an address is BAR-relative or absolute. Errors here would silently corrupt device programming. Endianness-sensitive masks (`CN6XXX_INPUT_CTL_MASK`) are compile-time conditional and worth checking on non-LE builds.
- Study notes: group the definitions by hardware block rather than reading linearly; queue and interrupt macros are the most operationally important.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn68xx_device.c`
- Purpose: CN68xx-specific LiquidIO backend that reuses CN6xxx common code but adjusts DPI setup, packet control, PCIe MRRS, card-type selection, and a vendor-message workaround.
- Important symbols: `lio_setup_cn68xx_octeon_device()`, `lio_cn68xx_soft_reset()`, `lio_cn68xx_setup_device_regs()`, `lio_cn68xx_set_dpi_regs()`, `lio_cn68xx_vendor_message_fix()`, and `lio_is_210nv()`.
- Dependencies: CN66xx shared backend and regs, CN68xx-specific regs, LiquidIO config selection (`LIO_410NV` vs `LIO_210NV`), PCI config/MMIO.
- Integration role: specializes the CN6xxx function table/config for CN68xx variants while delegating most queue/interrupt logic to shared CN6xxx code.
- Risks: card type is inferred from `MIO_QLM4_CFG`; wrong interpretation would select the wrong config profile. DPI engine FIFO sizing and enable sequencing are hardware-specific and easy to regress. The vendor-message mask tweak is unexplained outside the brief comment.
- Study notes: this file is mostly delta-on-top-of-CN6xxx; study it by diffing mentally against `lio_setup_cn66xx_octeon_device()`.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn68xx_device.h`
- Purpose: minimal declaration header for CN68xx setup.
- Important symbols: `lio_setup_cn68xx_octeon_device()`.
- Dependencies: none beyond the core `octeon_device` declaration elsewhere.
- Integration role: exposes the CN68xx backend entrypoint to the larger LiquidIO core.
- Risks: none in the header itself.
- Study notes: intentionally thin because CN68xx reuses CN66xx shared interfaces.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn68xx_regs.h`
- Purpose: supplement to CN66xx register definitions containing CN68xx-specific registers and masks.
- Important symbols: `CN68XX_SLI_IQ_PORT_PKIND`, `CN68XX_SLI_TX_PIPE`, and `CN68XX_INTR_PIPE_ERR`.
- Dependencies: relies on `CN6XXX_IQ_OFFSET` from the shared CN66xx register header.
- Integration role: carries the small variant-specific hardware ABI needed by the CN68xx backend without duplicating the much larger CN66xx map.
- Risks: small but essential; incorrect `TX_PIPE` programming would alter pipe count assignment for output queues.
- Study notes: use only together with `cn66xx_regs.h`; alone it is intentionally incomplete.
