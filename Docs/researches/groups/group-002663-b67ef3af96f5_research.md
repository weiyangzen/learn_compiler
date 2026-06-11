## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_define.h`
Central ABI header for the Sunplus dual-port switch MAC: interrupt bits, register field masks, descriptor counts/layout, and the core runtime structs `spl2sw_mac_desc`, `spl2sw_skb_info`, `spl2sw_common`, and `spl2sw_mac`. It ties the driver to Linux netdev/PHY/DMA types and encodes the whole ring contract; study the ownership bits and fixed queue sizes first, and note the visible 32-bit DMA/address assumption (`u32 mapping`, 32-bit descriptor addresses).

## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_desc.c`
Implements descriptor/ring lifecycle for the Sunplus driver: coherent allocation, RX skb provisioning, TX/RX cleanup, ring flush/reset, and the contiguous DMA layout of `TX + guard + RX0 + RX1`. It depends on `spl2sw_common` state plus Linux DMA/SKB APIs; main risks are partial-init cleanup complexity, `netdev_alloc_skb(NULL, ...)` without a device, and continued reliance on 32-bit DMA mappings.

## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_desc.h`
Thin declaration header for descriptor helpers used by probe, reset, and teardown paths. It assumes callers already pulled in type definitions from `spl2sw_define.h`, so include order matters.

## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_driver.c`
Top-level platform/netdev glue for the Sunplus MAC: probe/remove, open/stop, transmit, MAC address sourcing from nvmem, DT child-port discovery, and per-port netdev registration. It integrates descriptors, MAC programming, MDIO, PHY, IRQ, and NAPI, but visible failure paths after `spl2sw_descs_init()` leak descriptor resources, and successful DT node lookups (`ethernet-ports`, `phy-handle`) are not visibly `of_node_put()`'d.

## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_int.c`
Handles Sunplus RX/TX completion via NAPI and the shared interrupt handler, with descriptor consumption, skb replacement, stats updates, and interrupt mask toggling around polling. It depends on `spl2sw_common` rings/registers and Linux NAPI/DMA helpers; the main visible correctness risk is unconditional `napi_complete()` in both poll functions even when `budget` may be exhausted, plus fragile TX stats attribution via `ffs(FIELD_GET(TXD_VLAN, cmd))`.

## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_int.h`
Prototype header for the Sunplus NAPI pollers and ISR. Like the other small headers here, it relies on prior inclusion of kernel type definitions rather than including them itself.

## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_mac.c`
Programs Sunplus switch/MAC registers: global hardware init, port enable/disable, software reset, MAC address table add/delete, and RX filter mode. It sits between probe/open paths and raw register ABI; study the register programming order and memory barriers, and treat the bit-inversion logic in `spl2sw_mac_rx_mode_set()` plus the fixed `MAC_W_LAN_PORT_0` use in `spl2sw_mac_addr_del()` as review points.

## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_mac.h`
Declaration header for MAC/register control helpers used by probe, open/stop, timeout recovery, and rx-mode updates. It is purely interface surface for `spl2sw_mac.c`.

## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_mdio.c`
Implements a custom MDIO bus by temporarily rewriting `L2SW_MAC_FORCE_MODE`, issuing commands through PHY control registers, and registering an OF-backed `mii_bus`. Integration is straightforward with phylib, but the transaction temporarily changes `ext_phy0_addr` outside the polling window and depends on command/status bit values matching (`READ_CMD=0x02`, `WRITE_CMD=0x01` vs ready bits), so serialized access is essential.

## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_mdio.h`
Minimal public interface for MDIO init/remove. The actual bus semantics live entirely in `spl2sw_mdio.c`.

## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_phy.c`
Provides phylib connection/removal and the link-change callback that mirrors PHY link/speed/duplex/pause state into RMII force-mode bits. It integrates per-netdev PHYs onto shared MAC state; the visible risk is concurrent link callbacks for two ports racing on the same `L2SW_MAC_FORCE_MODE` register without extra locking.

## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_phy.h`
Prototype header for PHY connect/remove helpers. It is a narrow facade over `spl2sw_phy.c`.

## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_register.h`
Register map for the Sunplus switch/MAC block, covering interrupt status/mask, descriptor base pointers, PHY access, VLAN, CPU/port control, and queue trigger registers. This file is the hardware ABI for all Sunplus `.c` files; study it alongside `spl2sw_define.h` to understand which fields are software-owned versus hardware-owned.

## `sources/bpf-next/drivers/net/ethernet/synopsys/Kconfig`
Build-time configuration entry for Synopsys Ethernet support, defining `NET_VENDOR_SYNOPSYS`, `DWC_XLGMAC`, and optional `DWC_XLGMAC_PCI`, with `BITREVERSE` and `CRC32` selected for the XLGMAC core. In this subset the only visible bus front-end is PCI, so enabling `DWC_XLGMAC` without PCI is only sensible if other glue exists elsewhere.

## `sources/bpf-next/drivers/net/ethernet/synopsys/Makefile`
Links the XLGMAC core from `net`, `desc`, `hw`, `common`, and `ethtool` objects, with `dwc-xlgmac-pci.o` added conditionally for PCI support. It shows the layering clearly: common/core logic is bus-agnostic, PCI is just a front-end.

## `sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-common.c`
Common probe/remove and capability discovery layer for XLGMAC: default configuration, MAC address seeding, hardware feature parsing, queue-count sizing, RSS table/key initialization, feature advertisement, and final netdev registration. It depends on unseen core types/ops from `dwc-xlgmac.h`; the standout visible risk is the hard-coded static test MAC address rather than firmware/platform sourcing.

## `sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-desc.c`
Owns XLGMAC channel/ring allocation, descriptor backing memory, split-header RX page allocation, TX skb/frag DMA mapping, and desc-op vtable setup. It is the resource/mapping backbone for `dwc-xlgmac-net.c` and `dwc-xlgmac-hw.c`; visible issues include a leak if `xlgmac_init_ring()` allocates coherent descriptors and then fails to allocate `desc_data_head`, and silent partial RX initialization because `xlgmac_rx_desc_init()` breaks on map failure but still calls `hw_ops->rx_desc_init()`.

## `sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-ethtool.c`
Implements ethtool support for driver metadata, debug level, queue counts, coalescing, and a large stats table backed by `pdata->stats` plus MMC reads. It integrates userspace observability/configuration cleanly; study the offset-based stats table because correctness depends entirely on `struct xlgmac_pdata` layout matching the hard-coded offsets.

## `sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-hw.c`
Large hardware backend for XLGMAC: DMA/MTL/MAC programming, descriptor formatting/parsing, flow control, VLAN/RSS/filtering, MMC stats, interrupt enable/disable, speed selection, and reset/init sequencing through `xlgmac_init_hw_ops()`. It is the core hardware contract for the whole driver; visible high-risk spots are `xlgmac_enable_dma_interrupts()` computing `dma_ch_ier` but writing `dma_ch_isr` to `DMA_CH_IER`, and `xlgmac_flush_tx_queues()` polling a stale `regval` without rereading the register.

## `sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-net.c`
Netdev-facing runtime for XLGMAC: open/close, xmit, NAPI polling, shared/per-channel IRQ handling, queue stop/wake, restart work, MTU/features changes, VLAN hooks, and RX skb assembly. It ties together desc ops and hw ops, but `xlgmac_start()` ignores the return value of `hw_ops->init(pdata)`, PHY initialization is still a visible `TODO`, and restart work is scheduled from timeout/FBE paths without an obvious cancel path in close/remove.

## `sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-pci.c`
PCI front-end for XLGMAC: enables the device, maps the first non-empty BAR, sets bus mastering, packages IRQ/MMIO into `xlgmac_resources`, and calls the common probe/remove helpers. It is intentionally thin; the main review point is the assumption that the first non-zero BAR is the correct MAC register window.

## `sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-reg.h`
Exhaustive register/bitfield definition header for XLGMAC MAC, MMC, MTL, DMA, and descriptor formats, plus helper address macros like `XLGMAC_MTL_REG` and `XLGMAC_DMA_REG`. This is the binary interface the Synopsys driver programs against; study it with `dwc-xlgmac-hw.c`, and note placeholder/opaque names like `DMA_SBMR_UNDEF_*` where the code is relying on undocumented or underspecified hardware bits.
