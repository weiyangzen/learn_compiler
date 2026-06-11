## `sources/bpf-next/drivers/net/ethernet/broadcom/b44.c`

Purpose: Linux netdev driver for Broadcom 44xx/47xx 10/100 Ethernet MACs on SSB, with optional PCI host registration. It owns probe/remove, open/close, DMA rings, interrupt/NAPI RX/TX, PHY/MDIO control, ethtool, WoL, suspend/resume, and periodic hardware stats collection.

Important symbols/configuration:
- Driver identity and defaults: `DRV_MODULE_NAME`, `B44_DEF_MSG_ENABLE`, `B44_TX_TIMEOUT`, `B44_{MIN,MAX}_MTU`, ring sizes/pending defaults.
- Ring helpers: `TX_BUFFS_AVAIL`, `NEXT_TX`, `B44_TX_WAKEUP_THRESH`, `RX_PKT_OFFSET`, `RX_PKT_BUF_SZ`.
- Reset kinds: `B44_FULL_RESET`, `B44_PARTIAL_RESET`, `B44_CHIP_RESET_*`.
- Core I/O helpers: `br32`, `bw32`, `b44_wait_bit`, MDIO helpers `__b44_{read,write}phy`.
- Data path: `b44_alloc_rx_skb`, `b44_recycle_rx`, `b44_rx`, `b44_tx`, `b44_start_xmit`, `b44_poll`, `b44_interrupt`.
- Lifecycle/control: `b44_init_rings`, `b44_alloc_consistent`, `b44_chip_reset`, `b44_init_hw`, `b44_open`, `b44_close`, `b44_suspend`, `b44_resume`.
- PHY/link/flow control: `b44_setup_phy`, `b44_check_phy`, `b44_adjust_link`, `b44_register_phy_one`.
- User-facing ops: `b44_ethtool_ops`, `b44_netdev_ops`, `b44_ioctl`, WoL helpers.

Dependencies:
- Heavy kernel net stack integration: `net_device`, NAPI, ethtool, BQL (`netdev_sent_queue`/`completed_queue`), phylib, `mii_if_info`.
- Bus/device layer: `ssb`, optional PCI host glue under `CONFIG_B44_PCI`.
- DMA API and cache sync discipline, including fallback “ring hack” paths when coherent allocations fail or must stay below 30-bit DMA.
- Register/flag layout from local header `b44.h`.

Integration role:
- Acts as the full hardware adaptation layer between Linux netdev/phylib and Broadcom B44 MAC/PHY/DMA engines.
- Supports both internal PHY handling and external PHY attachment through phylib/fixed PHY for some boardflag cases.
- Uses a timer, not only interrupts, to refresh MIB stats and poll PHY state on non-phylib/internal-PHY paths.

Risks:
- Hardware limitation to 30-bit DMA is worked around with bounce buffers and fallback allocations; failures here directly affect RX/TX reliability and performance.
- Multiple reset/reinit paths (`RFO`, timeout, generic errors, MTU/ringparam changes, suspend/resume) are state-heavy and easy regression points.
- RX path mixes recycle/copybreak/replace-buffer logic; descriptor ownership and DMA sync ordering are critical.
- Several hardware quirks are encoded as flags (`*_RING_HACK`, `BUGGY_TXPTR`, `REORDER_BUG`, forced copybreak), so behavior depends strongly on chip revision/platform.
- Some paths use `netif_receive_skb` instead of GRO-aware helpers; throughput behavior is intentionally simple/older.

Study notes:
- Read in this order: probe/invariants -> `b44_init_hw`/`b44_chip_reset` -> RX/TX ring management -> PHY/link flow -> ethtool/WoL.
- Track `bp->flags`; it is the main runtime state carrier for speed/duplex/pause/quirks/WoL.
- The `b44_hw_stats` memory layout must stay aligned with `B44_STAT_REG_DECLARE` and the update loops.

## `sources/bpf-next/drivers/net/ethernet/broadcom/b44.h`

Purpose: Register map, descriptor format, stats layout, flags, and main private state for the `b44` driver.

Important symbols/configuration:
- Full MMIO register definitions for device control, DMA, RX/TX MAC, CAM, MDIO, MIB, and WoL pattern support.
- Descriptor ABI: `struct dma_desc`, `DMA_TABLE_BYTES`, `DESC_CTRL_*`.
- RX buffer ABI: `struct rx_header`, `RX_HEADER_LEN`, `RX_FLAG_*`, `RX_COPY_THRESHOLD`.
- Multicast/PHY constants: `B44_MCAST_TABLE_SIZE`, `B44_PHY_ADDR_NO_LOCAL_PHY`, `B44_PHY_ADDR_NO_PHY`, `B44_MDC_RATIO`.
- Stats schema macro: `B44_STAT_REG_DECLARE` used to generate both ethtool string names and `struct b44_hw_stats`.
- Private state: `struct b44` with rings, indices, NAPI, DMA addresses, device handles, PHY/MII objects, timer, flags, and stats sync object.

Dependencies:
- Pulls in `linux/brcmphy.h` for pseudo-PHY constants.
- Coupled tightly to `b44.c`; most macros are consumed there directly as hardware ABI.

Integration role:
- Defines the contract between the driver logic and hardware register/descriptor layout.
- Centralizes the runtime state machine in `struct b44`, especially ring indices and capability/quirk flags.

Risks:
- `B44_STAT_REG_DECLARE` ordering is semantically significant because `b44_stats_update()` increments registers linearly into the struct.
- `DMA_TABLE_BYTES` and 12-bit descriptor offset assumptions are hardware-facing; mismatches would corrupt DMA.
- Flag space in `struct b44` multiplexes link state, policy, and quirk bits; accidental reuse or misinterpretation would be high impact.

Study notes:
- Compare the register groups here with the initialization and reset sequences in `b44.c`.
- The header makes clear that this driver is descriptor-ring based, single-queue, and heavily register-programmed rather than abstracted by shared helpers.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bcm4908_enet.c`

Purpose: Platform Ethernet driver for Broadcom BCM4908 gigabit hardware using a Unimac MAC block and a simple RX/TX DMA engine with separate NAPI instances per ring.

Important symbols/configuration:
- Ring sizing/constants: `ENET_TX_BDS_NUM`, `ENET_RX_BDS_NUM`, `ENET_RX_BDS_NUM_MAX`, `ENET_DMA_INT_DEFAULTS`, `ENET_DMA_MAX_BURST_LEN`.
- Buffer sizing: `ENET_MTU_MAX`, `BRCM_MAX_TAG_LEN`, `ENET_MAX_ETH_OVERHEAD`, `ENET_RX_SKB_BUF_*`.
- Internal types: `struct bcm4908_enet_dma_ring_bd`, `struct bcm4908_enet_dma_ring_slot`, `struct bcm4908_enet_dma_ring`, `struct bcm4908_enet`.
- MMIO helpers: `enet_read/write/maskset`, plus Unimac-scoped helpers.
- DMA lifecycle: `bcm4908_enet_dma_alloc`, `*_reset`, `*_init`, `*_uninit`, RX buffer allocator, ring enable/disable/interrupt helpers.
- Netdev path: `bcm4908_enet_open`, `stop`, `start_xmit`, `poll_rx`, `poll_tx`, `change_mtu`, `probe`, `remove`.

Dependencies:
- Uses platform device/OF probing, `of_get_ethdev_address`, DMA coherent memory, NAPI, and the local register headers `bcm4908_enet.h` and `unimac.h`.
- No phylib handling is visible here; MAC link state is effectively forced through status register programming in `bcm4908_enet_gmac_init()`.

Integration role:
- Bridges DT-provided BCM4908 ENET hardware into Linux netdev with a compact, mostly self-contained DMA and interrupt model.
- Uses one RX IRQ and optional separate TX IRQ; if no TX IRQ exists, TX reclaim is opportunistically scheduled from `ndo_start_xmit`.

Risks:
- `bcm4908_enet_open()` ignores the return value of `bcm4908_enet_dma_init()`, so partial init failures could leave the device brought up inconsistently.
- RX stop warning text says `"Timeout waiting for DMA TX stop"` inside RX disable path, suggesting a copy/paste bug in diagnostics.
- TX/RX descriptor wrap handling is subtle; TX uses `length - 1` as the effective ring limit in several places, so off-by-one assumptions deserve scrutiny.
- RX error handling often `break`s rather than continuing after a single bad packet/allocation failure, reducing progress under pressure.
- No explicit link/PHY management in this file means integration assumes external setup or fixed behavior.

Study notes:
- Read `bcm4908_enet_dma_alloc_rx_buf()` and both poll functions closely; that is the core runtime behavior.
- Compare the descriptor `ctl` bit usage here to the constants in `bcm4908_enet.h`; the hardware contract is intentionally thin and direct.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bcm4908_enet.h`

Purpose: Register offsets and DMA descriptor bit definitions for the BCM4908 Ethernet driver.

Important symbols/configuration:
- Top-level ENET, GMAC status, flush, and DMA controller/channel registers.
- Per-channel config/state RAM offsets: `ENET_DMA_CH*_CFG`, `ENET_DMA_CH*_STATE_RAM`, and nested offsets like `ENET_DMA_CH_CFG_INT_MASK`.
- DMA control bits: channel enable, interrupt causes, max burst selector.
- Descriptor control layout: `DMA_CTL_STATUS_*`, `DMA_CTL_LEN_DESC_BUFLENGTH`, shift/mask constants.

Dependencies:
- Consumed directly by `bcm4908_enet.c`; also conceptually paired with `unimac.h` for MAC-side programming.

Integration role:
- Serves as the hardware ABI for programming DMA rings and basic ENET/GMAC state.
- Keeps the driver source readable by naming every MMIO offset and descriptor bit explicitly.

Risks:
- Descriptor bit layout is central to both TX and RX logic; any mistake in length/OWN/SOP/EOP/WRAP usage would immediately break packet transfer.
- `ENET_MIB` block is defined but not meaningfully used in the visible driver, so stats support appears minimal/incomplete here.

Study notes:
- Use this header when tracing `enet_write()` calls in probe/open/DMA setup.
- The driver’s runtime complexity is low largely because this header exposes a simple two-ring DMA programming model.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bcm63xx_enet.c`

Purpose: Combined driver for BCM63xx integrated Ethernet MAC and BCM63xx switch-backed Ethernet (`enetsw`) variants. It handles MDIO, DMA rings, NAPI, MIB stats, PHY/phylib integration, switch-port polling, ethtool, and shared register-space setup.

Important symbols/configuration:
- Module parameter: `copybreak` controls RX copy-vs-build threshold.
- Shared MMIO bases: `bcm_enet_shared_base[3]` for DMA/global register blocks shared across devices.
- MAC path helpers: `enet_*`; switch path helpers: `enetsw_*`; shared DMA helpers: `enet_dma_*`, `enet_dmac_*`, `enet_dmas_*`.
- MDIO: `do_mdio_op`, `bcm_enet_mdio_*`, switch MDIO helpers `bcmenet_sw_mdio_*`.
- RX/TX core: `bcm_enet_refill_rx`, `bcm_enet_receive_queue`, `bcm_enet_tx_reclaim`, `bcm_enet_poll`, `bcm_enet_start_xmit`.
- MAC device lifecycle: `bcm_enet_open/stop`, `bcm_enet_hw_preinit`, `bcm_enet_probe/remove`.
- Switch device lifecycle: `bcm_enetsw_open/stop`, `swphy_poll_timer`, `bcm_enetsw_probe/remove`.
- Stats/ethtool: `bcm_enet_gstrings_stats`, `bcm_enetsw_gstrings_stats`, deferred MIB update work, per-device ethtool ops.
- Registration: shared pseudo-driver plus two platform drivers in `drivers[]`.

Dependencies:
- Platform data driven: `bcm63xx_enet_platform_data`, `bcm63xx_enetsw_platform_data`, BCM63xx-specific register headers and IUDMA definitions.
- Kernel subsystems: phylib, generic MII ioctl, NAPI, DMA coherent memory, timers, workqueues, clocks, platform bus.
- Uses both direct PHY attachment and manual switch-port polling depending on variant.

Integration role:
- Provides two related netdev implementations over shared BCM63xx hardware blocks: a regular MAC-facing Ethernet device and an internal-switch-facing CPU port device.
- The “shared” platform driver exists solely to map common register windows before the functional drivers probe.

Risks:
- Very stateful open/stop sequences with many allocations and partial unwinds; error handling must stay aligned across MAC and switch variants.
- RX refill/deferred timer path can repeatedly rearm under memory pressure; interactions with NAPI and stop paths are delicate.
- DMA ownership and reclaim rely on explicit barriers and descriptor bit shifts (`dma_desc_shift`), making SoC-specific platform data correctness critical.
- Switch link handling is polled, not interrupt-driven, and depends on `used_ports[]` metadata plus internal/external PHY heuristics.
- Stats handling differs by variant: MAC counters are accumulated with deferred work and self-clearing MIB reads, while switch stats are read live into stored fields.

Study notes:
- Separate the file mentally into three parts: common MAC driver, switch driver, shared-register bootstrap.
- Track `struct bcm_enet_priv`; almost every subsystem feature is represented there.
- The platform data contract is essential here; many behavioral choices are not auto-discovered.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bcm63xx_enet.h`

Purpose: BCM63xx Ethernet private definitions: MIB register IDs, default ring/burst parameters, max MTU rules, runtime stats struct, and the main `bcm_enet_priv` state container used by both MAC and switch modes.

Important symbols/configuration:
- Defaults: `BCMENET_DEF_RX_DESC`, `BCMENET_DEF_TX_DESC`, `BCMENET_DMA_MAXBURST`, `BCMENETSW_DMA_MAXBURST`, `BCMENET_TX_FIFO_TRESH`, `BCMENET_MAX_MTU`.
- MAC MIB register indices `ETH_MIB_*` and switch MIB indices `ETHSW_MIB_*`.
- `struct bcm_enet_mib_counters` holds both MAC and switch-style stat fields.
- `struct bcm_enet_priv` contains MMIO bases, IRQs, DMA rings, RX/TX counters and buffers, PHY state, pause/forced-link settings, clocks, work/timers, switch-port metadata, and DMA configuration knobs.

Dependencies:
- Pulls BCM63xx-specific register and DMA headers plus generic MII/PHY/platform types.
- Strongly coupled to `bcm63xx_enet.c`; field names line up with open/stop, NAPI, stats, and MDIO logic there.

Integration role:
- Central state carrier for both standalone Ethernet MAC and switch CPU-port implementations.
- Encodes hardware variability via platform-populated fields like `dma_has_sram`, `dma_chan_width`, `dma_desc_shift`, `used_ports`, and PHY topology flags.

Risks:
- `struct bcm_enet_mib_counters` is shared across two stat schemes; semantic reuse of fields across MAC/switch mode can be confusing.
- Many runtime decisions depend on platform data filling `bcm_enet_priv` correctly; wrong DMA/PHY fields would cause non-obvious failures.
- RX/TX ring bookkeeping fields are manually managed and reused across both variants, so invariant drift is a maintenance risk.

Study notes:
- This header is the map for reading the large `.c` file: identify which `bcm_enet_priv` fields belong to DMA, PHY, stats, or switch-port logic.
- The split between generic stats/timers/work and variant-specific fields explains why one private struct serves both drivers.
