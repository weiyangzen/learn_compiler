## `sources/bpf-next/drivers/net/ethernet/xilinx/xilinx_axienet_main.c`
- Purpose/integration: main Xilinx Axi Ethernet netdev driver; probes DT-described MAC/DMA blocks, manages phylink/PCS/MDIO hookup, supports two TX/RX backends (`legacy` BD-ring DMA vs `dmaengine` scatter-gather path), and exposes ethtool, NAPI, IRQ, multicast, MTU, pause, coalescing, and stats operations.
- Important symbols/config: ring defaults and limits (`TX_BD_NUM_DEFAULT`, `RX_BD_NUM_DEFAULT`, `TX_BD_NUM_MAX`, `RX_BD_NUM_MAX`), option table `axienet_options[]` mapping feature bits to MAC registers, DMA CR helpers (`axienet_calc_cr`, `axienet_update_coalesce_{rx,tx}`), phylink/PCS ops, and DT knobs such as `xlnx,txcsum`, `xlnx,rxcsum`, `xlnx,rxmem`, `xlnx,switch-x-sgmii`, `xlnx,phy-type`, `pcs-handle`, `dmas`, `axistream-connected`.
- Dependencies/study notes: relies heavily on `xilinx_axienet.h` for register layout and helper macros, Linux networking (`net_device_ops`, NAPI, phylink, ethtool, DIM), DMA APIs, and optional clock framework; probe contains key bring-up logic for clock enable, DMA width autodetect, IRQ sourcing, MAC address sourcing, and MDIO/phylink creation.
- Risks: `axienet_open()` overwrites `axienet_device_reset()`’s return value and can continue after reset failure; `axienet_start_xmit_dmaengine()` advances `tx_ring_head` before SG prep/map and never rolls it back on error; dmaengine stop/free path drops ring wrapper objects without visible skb/DMA cleanup; `axienet_ethtools_get_ethtool_stats()` fills sparse/out-of-range indices (`data[10]`) inconsistent with the 9 exported stat strings.

## `sources/bpf-next/drivers/net/ethernet/xilinx/xilinx_axienet_mdio.c`
- Purpose/integration: standalone MDIO bus implementation for Axi Ethernet; `axienet_mdio_setup()` allocates/registers `mii_bus`, while read/write paths drive the MAC’s MDIO control/data registers and are consumed by the main driver’s phylink/PHY setup.
- Important symbols/config: `DEFAULT_MDIO_FREQ`, `DEFAULT_HOST_CLOCK`, `axienet_mdio_wait_until_ready()`, MDC gate helpers, and `axienet_mdio_enable()` clock-divisor programming; DT child node `mdio` can override `clock-frequency`.
- Dependencies/study notes: depends on AXI clock from the main driver, OF MDIO registration, and register helpers from `xilinx_axienet.h`; notable legacy fallback guesses host clock from `/cpu/clock-frequency` when no AXI clock is present.
- Risks: clock-divisor logic is legacy and heuristic-heavy; missing or odd clock data can still register a bus with guessed timing, and setup/teardown assumes the main driver serializes reset-vs-MDIO access with its MII lock.

## `sources/bpf-next/drivers/net/ethernet/xilinx/xilinx_emaclite.c`
- Purpose/integration: simple Xilinx EmacLite driver for the lightweight MAC core; uses memory-mapped ping-pong TX/RX buffers instead of DMA rings, optional internal MDIO bus, and classic interrupt-driven RX/TX completion without NAPI.
- Important symbols/config: buffer/register layout (`XEL_*`), `struct net_local`, aligned copy helpers for 16/32-bit buffer format conversion, `xemaclite_send_data()`/`xemaclite_recv_data()`, and DT properties `xlnx,tx-ping-pong`, `xlnx,rx-ping-pong`, `phy-handle`.
- Dependencies/study notes: integrates with PHYLIB via `of_phy_connect()`, ethtool link settings via generic PHY helpers, and OF resource/clock helpers; MDIO registration is conditional and also detects when another EmacLite instance already owns the shared MDIO block.
- Risks: only one deferred TX skb is buffered, so throughput/backpressure behavior is intentionally minimal; `get_bool()` expects a 32-bit property payload rather than pure DT boolean presence; MAC address setter does not do its own validation beyond net core expectations.

## `sources/bpf-next/drivers/net/ethernet/xircom/Kconfig`
- Purpose/integration: vendor gate for Xircom Ethernet drivers under PCMCIA; `NET_VENDOR_XIRCOM` is just a menu switch and `PCMCIA_XIRC2PS` controls the actual 16-bit PCMCIA driver build.
- Important symbols/config: `NET_VENDOR_XIRCOM` defaults `y` but depends on `PCMCIA`; `PCMCIA_XIRC2PS` is tristate and also requires `HAS_IOPORT`, matching the driver’s heavy port-I/O implementation.
- Study notes/risks: build-time surface is intentionally tiny; no hidden selects besides direct dependency gating, so runtime capability depends almost entirely on the legacy PCMCIA stack being enabled.

## `sources/bpf-next/drivers/net/ethernet/xircom/Makefile`
- Purpose/integration: compiles the Xircom subtree’s only object, `xirc2ps_cs.o`, when `CONFIG_PCMCIA_XIRC2PS` is enabled.
- Important symbols/config: direct `obj-$(CONFIG_PCMCIA_XIRC2PS)` mapping; no link-order tricks or subdirectories here.
- Study notes/risks: this file is mechanically simple; all behavioral complexity lives in `xirc2ps_cs.c`.

## `sources/bpf-next/drivers/net/ethernet/xircom/xirc2ps_cs.c`
- Purpose/integration: legacy PCMCIA Ethernet driver for many Xircom/Accton/Compaq/Intel/Toshiba-branded 16-bit cards; handles CIS parsing, port/IRQ allocation, optional modem-function coexistence, direct register I/O, RX/TX, multicast filtering, manual MII bit-banging, suspend/resume, and ethtool/ioctl entry points.
- Important symbols/config: large register/page map (`XIRCREG*`), card taxonomy (`XIR_*`), module params (`if_port`, `full_duplex`, `do_sound`, `lockup_hack`), `struct local_info`, `xirc2ps_config()` resource choreography, `do_reset()`/`init_mii()` media setup, and PCMCIA ID table `xirc2ps_ids[]`.
- Dependencies/study notes: tightly coupled to the PCMCIA core and old-style port I/O (`inb/outb/insw/outsw`); receives frames entirely in interrupt context, uses a workqueue only for TX timeout recovery, and keeps a software multicast table limited to 9 exact addresses before falling back to broader filtering.
- Risks: global `maxrx_bytes` is shared across devices and adaptively mutated in IRQ context; card bring-up has many vendor/CIS heuristics and manual BAR/CCR programming paths, especially for modem combo cards; lack of NAPI and long IRQ loops make latency/backpressure behavior a likely maintenance hotspot.

## `sources/bpf-next/drivers/net/ethernet/xscale/Kconfig`
- Purpose/integration: enables Intel IXP4xx/XScale Ethernet support and optional IXP46x PTP clock support.
- Important symbols/config: `NET_VENDOR_XSCALE` depends on ARM/IXP4xx/NPE/QMGR stack; `IXP4XX_ETH` selects `PHYLIB`, `OF_MDIO`, `NET_PTP_CLASSIFY`; `PTP_1588_CLOCK_IXP46X` depends on `IXP4XX_ETH` plus PTP clock core availability.
- Study notes/risks: the menu expresses that the Ethernet driver is OF-based and optionally time-stamping capable; the PTP option is boolean, not tristate, which matches the shared-header stub logic in this subset.

## `sources/bpf-next/drivers/net/ethernet/xscale/Makefile`
- Purpose/integration: builds IXP4xx Ethernet and, conditionally before it, the IXP46x PTP clock object.
- Important symbols/config: guarded link-order block keeps `ptp_ixp46x.o` before `ixp4xx_eth.o` “to avoid deferred probing”; `ixp4xx_eth.o` always builds with `CONFIG_IXP4XX_ETH`.
- Study notes/risks: the comment matters because the Ethernet driver calls into the PTP provider via `ixp46x_ptp_find()` and otherwise falls back to `-EPROBE_DEFER`.

## `sources/bpf-next/drivers/net/ethernet/xscale/ixp46x_ts.h`
- Purpose/integration: register/bitfield ABI for the IXP46x time-sync/PTP block, shared by the Ethernet driver and the PTP clock driver.
- Important symbols/config: register maps `struct ixp46x_ts_regs` and `struct ixp46x_channel_ctl`, timing constants `DEFAULT_ADDEND` and `TICKS_NS_SHIFT`, event/control bits (`TSCR_*`, `TSER_*`, `TX_SNAPSHOT_LOCKED`, `RX_SNAPSHOT_LOCKED`), and `ixp46x_ptp_find()`.
- Study notes/risks: the inline stub under `!CONFIG_PTP_1588_CLOCK_IXP46X` cleanly degrades callers to `-ENODEV`; this header is the key binary contract for MMIO field layout and timestamp scaling.

## `sources/bpf-next/drivers/net/ethernet/xscale/ixp4xx_eth.c`
- Purpose/integration: OF-based Intel IXP4xx Ethernet MAC/NPE driver; programs MAC registers, allocates descriptor pools and queue-manager queues, exchanges control messages with NPE firmware, integrates PHYLIB, and optionally attaches RX/TX PTP timestamps from the IXP46x timer block.
- Important symbols/config: queue topology macros (`TX_QUEUE`, `RXFREE_QUEUE`, `TXDONE_QUEUE`), descriptor format `struct desc`, per-port state `struct port`, NPE message protocol (`struct msg`, `NPE_*` commands), global MDIO bus helpers, and netdev operations including `ndo_hwtstamp_{get,set}`.
- Dependencies/study notes: depends on IXP4xx NPE/QMGR subsystems, OF phandles (`intel,npe-handle`, `queue-rx`, `queue-txready`, optional `mdio` child), PHYLIB, DMA pools/mapping, and optional `ptp_ixp46x`; RX/TX completion is split between NAPI (`eth_poll`) and QMgr IRQ callbacks.
- Risks: MDIO ownership is global but `ixp4xx_eth_remove()` unconditionally calls `ixp4xx_mdio_remove()`, so multi-port/shared-MDIO teardown looks fragile; `ixp4xx_do_change_mtu()` assigns `msg.byte2 = chunks << 8` / `msg.byte3 = chunks << 8`, which is suspicious for 8-bit fields; timestamp matching only handles PTPv1 over IPv4/UDP, so hardware timestamp support is intentionally narrow.

## `sources/bpf-next/drivers/net/ethernet/xscale/ptp_ixp46x.c`
- Purpose/integration: platform PTP clock driver for the IXP46x timer block; exposes `ptp_clock_info` ops, handles external timestamp interrupts, and exports `ixp46x_ptp_find()` for the Ethernet driver.
- Important symbols/config: singleton `struct ixp_clock`, raw systime read/write helpers, ISR translating timer events into `PTP_CLOCK_EXTTS`, and PTP ops for `adjfine`, `adjtime`, `gettime64`, `settime64`, and EXTTS enable.
- Dependencies/study notes: depends on `ixp46x_ts.h`, platform MMIO/IRQs, `cpu_is_ixp46x()`, and the PTP clock core; probe preloads `addend`, target time, and clears the pending timer interrupt bit.
- Risks: implementation is effectively singleton/global, so multiple matching timer instances would overwrite shared state; `ixp46x_ptp_find()` returns `-EPROBE_DEFER` until registration completes, which is why xscale Makefile link order matters.

## `sources/bpf-next/drivers/net/fddi/Kconfig`
- Purpose/integration: top-level FDDI driver menu and per-adapter options for DEC and SysKonnect hardware.
- Important symbols/config: `FDDI` tristate gates the subtree; `DEFZA`, `DEFXX`, and `SKFP` expose TurboChannel/EISA/PCI variants, with `SKFP` additionally selecting `BITREVERSE`.
- Study notes/risks: this subset only shows configuration plumbing; the help text documents supported hardware breadth and points to `Documentation/networking/device_drivers/fddi/skfp.rst` for the SysKonnect driver.

## `sources/bpf-next/drivers/net/fddi/Makefile`
- Purpose/integration: wires FDDI configuration symbols to build outputs: `defxx.o`, `defza.o`, and the `skfp/` subdirectory.
- Important symbols/config: straightforward `obj-$(CONFIG_...)` mappings; `SKFP` is a subdir, unlike the DEC single-object drivers.
- Study notes/risks: no ordering or special rules are visible here; ABI/behavioral details live outside this subset.
