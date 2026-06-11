## `sources/bpf-next/drivers/net/ethernet/sun/sungem.h`
- Hardware definition header for the Sun GEM driver: global register map, TX/RX DMA blocks, MAC/MIF/PCS/WOL register bits, PHY-specific MII constants, descriptor formats, and the main `struct gem`.
- Important symbols: `GREG_*` top-level IRQ/reset/status controls, `TXDMA_*`/`RXDMA_*` ring programming, `MAC_*` config/status bits, `MIF_*` management interface framing, `PCS_*` SERDES/PCS controls, descriptor bitfields `TXDCTRL_*` and `RXDCTRL_*`.
- Descriptor/ring rules are explicit and easy to miss: descriptor tables must be 2K-aligned, RX descriptors are posted in groups of 4, RX ring cannot wrap naturally, and `NEXT_TX/NEXT_RX` assume power-of-two ring sizes.
- Integration role: ABI contract between the unseen GEM C driver and the ASIC. `struct gem` ties Linux netdev/NAPI/PCI/OF state to DMA rings, PHY handling, reset work, timers, and WOL support.
- Risks/study notes: top-level status auto-clears on `GREG_STAT` reads but not `GREG_STAT2`; reset bits must be polled to zero before any programming; TX FIFO threshold comments warn that non-max settings can trigger underruns; `RXDCTRL_FRESH(gp)` depends on runtime `rx_buf_sz` and offset math from the driver.

## `sources/bpf-next/drivers/net/ethernet/sun/sunhme.c`
- Full HME/BigMac driver implementation for SBUS and PCI, covering probe/remove, PHY access, autonegotiation, DMA ring setup, interrupt handling, TX/RX paths, multicast programming, and ethtool support.
- Key abstractions: bus-dependent accessors (`hme_write32`, `hme_write_rxd`, `hme_read_desc32`), MII bit-bang/frame-mode helpers (`happy_meal_bb_*`, `happy_meal_tcvr_*`), timer-driven link state machine (`arbwait`, `lupwait`, `ltrywait`), and lifecycle functions `happy_meal_init/open/close/start_xmit/interrupt`.
- Dependencies: `sunhme.h`, Linux netdev/DMA/MII/ethtool/timer APIs, PCI and OF/platform plumbing, plus SBUS-specific register access on SPARC builds.
- Integration role: this is the operational driver for `sunhme.h` hardware definitions. It also handles Quattro/QFE aggregation on both SBUS and PCI and exports the module entry points.
- Concrete risks visible here: `unmap_partial_tx_skb()` never advances `first_entry`, so the cleanup loop can spin forever on DMA-map failure; `hme_get_link()` refreshes `sw_bmcr` but returns `sw_bmsr`, so link reporting can be stale; the driver is heavily quirk-driven and resets hardware aggressively on many error bits, which is correct for brittle hardware but makes fault paths important study targets.

## `sources/bpf-next/drivers/net/ethernet/sun/sunhme.h`
- Companion hardware/driver header for HME/BigMac: register offsets, bitfields, descriptor layout, ring sizing macros, PHY constants, driver state enums, and `struct happy_meal`.
- Important symbols: `GREG_*` global status/mask bits, `ETX_*`/`ERX_*` DMA engines, `BMAC_*` BigMAC core, `TCVR_*` MIF/PHY interface, DP83840-specific `CSCONFIG_*`, descriptor flags `RXFLAG_*`/`TXFLAG_*`, and feature flags `HFLAG_*`.
- Integration role: provides the compile-time ABI for `sunhme.c`. `struct happy_meal` encapsulates mapped register windows, coherent descriptor block, DMA-visible skbs, timer/autoneg state, transceiver selection, and Quattro metadata.
- Configuration details: `TX_RING_SIZE` and `RX_RING_SIZE` are fixed at 32 here; `ERX_CFG_DEFAULT(off)` bakes in checksum-start-at-14-bytes behavior; `happy_meal_alloc_skb()` enforces 64-byte RX alignment.
- Risks/study notes: ring math assumes power-of-two sizes; `happy_dev` is an untyped carrier for either `platform_device` or `pci_dev`; several flags (`HFLAG_*`) mix hardware capability and runtime state, so call sites matter more than names.

## `sources/bpf-next/drivers/net/ethernet/sun/sunqe.c`
- SBUS-only QuadEthernet/QEC driver implementing shared-controller setup plus per-channel MACE NIC handling: reset, ring init, RX/TX, multicast filter programming, IRQ servicing, and OF/platform probe/remove.
- Important functions: `qec_global_reset()`, `qe_stop()`, `qe_init()`, `qe_rx()`, `qe_tx_reclaim()`, `qe_start_xmit()`, `qe_set_multicast()`, `qec_interrupt()`, `get_qec()`, and `qec_ether_init()`.
- Dependencies: `sunqe.h`, SBUS/OF/SPARC helpers, coherent DMA, `net_device` APIs, and the AMD MACE programming model encoded in the header.
- Integration role: binds child `"qe"` nodes to a shared parent QEC controller, allocates one `net_device` per channel, and multiplexes all child interrupts through a single parent IRQ handler.
- Concrete risks visible here: ring indexing is inconsistent with the header definitions because `NEXT_TX/NEXT_RX` wrap at 256 while availability logic uses size 16 semantics; `qe_set_multicast()` can set `MREGS_MCONFIG_PROMISC` but never explicitly clears it on later non-promisc updates; error recovery calls back into `qe_init()` from IRQ context, so reset paths are performance-critical.

## `sources/bpf-next/drivers/net/ethernet/sun/sunqe.h`
- Hardware/driver definition header for Sun QuadEthernet: QEC global registers, per-channel control/status, AMD MACE register map, descriptor formats, DMA buffer layout, and state structs `sunqec`/`sunqe`.
- Important symbols: `GLOB_*` controller config/partitioning, `CREG_*` per-channel control and error bits, `MREGS_*` MACE programming interface, descriptor flags `RXD_*`/`TXD_*`, and ring/buffer structures `qe_init_block` and `sunqe_buffers`.
- Integration role: compile-time contract for `sunqe.c`; it defines the coherent descriptor block, in-memory packet buffers, and channel/controller state the driver fills in.
- Notable configuration: packet buffers are fixed-size (`PKT_BUF_SZ`/`RXD_PKT_SZ` 1664), TX and RX logical ring sizes are 16, but descriptor arrays reserve 256 entries.
- Risks/study notes: `NEXT_RX/NEXT_TX` wrap with `*_RING_MAXSIZE` rather than `*_RING_SIZE`, which matches the inconsistency visible in `sunqe.c`; `TX_BUFFS_AVAIL()` uses `TX_RING_SIZE`, so ring accounting deserves extra scrutiny.

## `sources/bpf-next/drivers/net/ethernet/sun/sunvnet.c`
- Front-end Sun LDOM virtual network driver. It creates/owns `net_device` instances, discovers logical ports via machine description/VIO, attaches ethtool ops and queue selection, and delegates most transport logic to `sunvnet_common.c`.
- Important symbols: supported protocol versions `vnet_versions`, port lookup helpers `__tx_port_find()`/`vnet_select_queue()`, per-device creation `vnet_new()` and reuse `vnet_find_or_create()`, and VIO probe/remove via `vnet_port_probe()`/`vnet_port_remove()`.
- Dependencies: VIO/LDC/MDESC infrastructure, `sunvnet_common.h`, RCU list traversal, NAPI, ethtool stats plumbing, and SPARC hypervisor networking APIs.
- Integration role: one `struct vnet` netdevice can aggregate multiple `vnet-port` peers sharing the same `local-mac-address`; per-port state lives in `struct vnet_port` and common code handles the handshake/dring dataplane.
- Risks/study notes: shared global `vnet_list` is mutex-protected while per-port membership uses RCU and `vp->lock`; queue selection falls back to a `switch_port` if no exact remote MAC match exists; stats exported through ethtool are a mix of device totals and per-port counters.

## `sources/bpf-next/drivers/net/ethernet/sun/sunvnet_common.c`
- Shared Sun LDOM virtual networking library implementing VIO attribute negotiation, LDC dring TX/RX, NAPI receive/event handling, TX cleanup timers, multicast propagation to switch ports, and utility entry points exported to `sunvnet.c`.
- Important functions: handshake path `sunvnet_send_attr_common()`, `sunvnet_handle_attr_common()`, `sunvnet_handshake_complete_common()`; data path `sunvnet_start_xmit_common()`, `vnet_rx_one()`, `vnet_walk_rx()`, `vnet_ack()`; lifecycle/helpers `vnet_port_reset()`, `sunvnet_port_free_tx_bufs_common()`, `sunvnet_port_add_txq_common()`.
- Dependencies: VIO/LDC APIs, exported hypervisor dring helpers, NAPI/GRO, checksum/GSO helpers, tracepoints in `trace/events/sunvnet.h`, and the struct/layout contracts from `sunvnet_common.h`.
- Integration role: this file is the real protocol engine. `sunvnet.c` mostly wires device discovery and queue selection into these common routines.
- Concrete risks visible here: `sunvnet_tx_timeout_common()` is stubbed out; `handle_attr_info()` tests `!(xfer_mode | VIO_NEW_DRING_MODE)` which likely fails to reject unsupported modes because it uses `|` instead of `&`; `vnet_rx_one()` computes checksum metadata from descriptor extensions, then later unconditionally sets `skb->ip_summed` based on `switch_port`, which can override earlier checksum decisions.
- Study notes: buffer alignment is a first-class requirement (`VNET_PACKET_SKIP`, 8-byte copies for LDC), TX “start trigger” ordering is carefully documented around `start_cons`, and offload handling may segment or linearize SKBs before mapping to export cookies.

## `sources/bpf-next/drivers/net/ethernet/sun/sunvnet_common.h`
- Shared header for the Sun VNET common library: ring sizing/constants, per-port TX cookie storage, multicast bookkeeping, queue-hash helpers, `struct vnet_port`, `struct vnet`, and exported common-function prototypes.
- Important symbols: `VNET_TX_RING_SIZE` 512, `VNET_MAXPACKET`, `VNET_MAXTSO`/`VNET_MINTSO`, `VNET_PACKET_SKIP`, `VNET_MAX_TXQS`, `struct vnet_tx_entry`, `struct vnet_port_stats`, `VNET_PORT_TO_NET_DEVICE()`, and `vnet_hashfn()`.
- Integration role: defines the common in-memory ABI used by both `sunvnet.c` and `sunvnet_common.c`; `struct vnet_port` contains VIO state, remote MAC, TX ring cookie cache, NAPI, timers, RX event state, and queue assignment.
- Dependencies: Linux interrupt/netdevice infrastructure plus LDC/VIO types pulled in transitively by users.
- Risks/study notes: per-port TX bookkeeping is large because every ring entry carries a full cookie array sized for max packet fragmentation; the port hash only uses `mac[4] ^ mac[5]`, so collisions are expected and list fallback is normal; most mutation requires external locking/RCU discipline rather than internal encapsulation.

## `sources/bpf-next/drivers/net/ethernet/sunplus/Kconfig`
- Kconfig entry point for Sunplus Ethernet drivers.
- Important symbols: `NET_VENDOR_SUNPLUS` vendor menu and `SP7021_EMAC` driver option.
- Dependencies/configuration: vendor menu depends on `ARCH_SUNPLUS || COMPILE_TEST`; `SP7021_EMAC` depends on `SOC_SP7021 || COMPILE_TEST` and selects `PHYLIB`.
- Integration role: controls whether the Sunplus driver objects in the sibling `Makefile` participate in the build; help text states the driver exposes two netdevice interfaces and the module name is `sp7021_emac`.
- Study note: this is minimal configuration glue only; there are no tunables beyond enable/module state.

## `sources/bpf-next/drivers/net/ethernet/sunplus/Makefile`
- Build recipe for the Sunplus Ethernet driver.
- Important symbols: `obj-$(CONFIG_SP7021_EMAC) += sp7021_emac.o` and the composite object list `spl2sw_driver.o spl2sw_int.o spl2sw_desc.o spl2sw_mac.o spl2sw_mdio.o spl2sw_phy.o`.
- Integration role: ties `CONFIG_SP7021_EMAC` from Kconfig to a multi-object linked module/built-in target.
- Study note: object split suggests separate concerns for core driver flow, interrupts, descriptor handling, MAC, MDIO, and PHY logic, but no behavior is visible here beyond composition.
- Risk: build linkage is all-or-nothing; missing any listed object or symbol mismatch will fail module linkage rather than Kconfig resolution.
