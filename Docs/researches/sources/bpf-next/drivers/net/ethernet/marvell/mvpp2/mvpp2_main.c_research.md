# Research: sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/mvpp2_main.c

Source group: `group-002529-2dc51f911186`
Grouped report: `Docs/researches/groups/group-002529-2dc51f911186_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/mvpp2_main.c`

- **Purpose:** Main Linux netdev driver implementation for Marvell PPv2 Ethernet controllers across PPv2.1/PPv2.2/PPv2.3. It owns controller bring-up/teardown, queue and descriptor lifecycle, buffer-manager pools, RX/TX datapaths, interrupt/NAPI handling, phylink/MAC configuration, XDP integration, ethtool ops, statistics, flow control, PTP timestamping, and platform probe/remove.

- **Important symbols/configuration:**
  - `queue_mode` module parameter selects RX/TX queue distribution: `MVPP2_QDIST_SINGLE_MODE` vs `MVPP2_QDIST_MULTI_MODE`; PPv2.1 forces single mode.
  - `mvpp2_pools[]` plus `mvpp2_setup_bm_pool()` define logical short/long/jumbo BM pool sizing.
  - MMIO helpers split between global register access (`mvpp2_read/write`) and per-thread windowed access (`mvpp2_thread_read/write`), which is critical because many queue/BM registers are thread-scoped.
  - Descriptor accessors (`mvpp2_txdesc_*`, `mvpp2_rxdesc_*`) abstract PPv2.1 vs PPv2.2+ descriptor layout differences.
  - Pool/BM lifecycle is centered on `mvpp2_bm_init()`, `mvpp2_bm_pool_create/destroy()`, `mvpp2_bm_pool_use[_percpu]()`, and `mvpp2_bm_switch_buffers()` for shared vs per-CPU pool mode.
  - RX/TX queue setup uses `mvpp2_rxq_init()`, `mvpp2_txq_init()`, aggregated TX queues via `mvpp2_aggr_txq_init()`, and cleanup via `mvpp2_cleanup_rxqs()/txqs()`.
  - Datapath core routines are `mvpp2_rx()` and `mvpp2_tx()`, with XDP helpers `mvpp2_run_xdp()`, `mvpp2_xdp_submit_frame()`, `mvpp2_xdp_xmit()`.
  - Link/MAC integration uses phylink ops (`mvpp2_phylink_ops`) plus PCS ops for GMAC and XLG (`mvpp2_phylink_gmac_pcs_ops`, `mvpp2_phylink_xlg_pcs_ops`); ACPI fallback uses `mvpp2_acpi_start()`.
  - Statistics/export path is split between per-CPU software stats and delayed hardware/MIB collection (`mvpp2_gather_hw_statistics`, `mvpp2_ethtool_get_stats`).
  - Probe path is `mvpp2_probe() -> mvpp2_init() -> mvpp2_port_probe()`; removal is `mvpp2_remove()`.

- **Dependencies and external interfaces visible here:**
  - Linux networking core: `net_device`, NAPI, XPS, GRO, ethtool, phylink, PHY framework, page_pool, XDP/BPF, PTP helpers, DMA API, workqueues, hrtimers, IRQ/core CPU APIs.
  - Internal driver headers: `mvpp2.h`, `mvpp2_prs.h`, `mvpp2_cls.h`; parser/classifier setup is delegated to functions such as `mvpp2_prs_default_init()`, `mvpp2_cls_init()`, `mvpp22_port_rss_*()`, `mvpp2_ethtool_cls_rule_*()`.
  - Firmware/SoC control dependencies include CM3 SRAM flow-control registers, `syscon`/`regmap` system-controller programming, COMPHY generic PHY operations, clocks, OF/ACPI firmware nodes, and Marvell MBUS DRAM windows.

- **Integration role:**
  - This is the central orchestration file tying hardware resources into the kernel netdev model.
  - It bridges platform discovery and SoC resource mapping with runtime per-port networking behavior.
  - It is also the compatibility layer across HW generations: many branches key off `priv->hw_version` to select descriptor format, register layout, FIFO/BM behavior, flow control, IRQ topology, and MAC mode handling.

- **Key behavior notes:**
  - Per-CPU BM pools are preferred on PPv2.2+ when enough BM pools exist; jumbo MTU forces fallback to shared pools. XDP requires per-CPU pools and enough TX queues.
  - RX path refills BM/page-pool buffers immediately and optionally runs XDP before skb creation; shared-pool mode uses DMA map/unmap, per-CPU mode uses `page_pool`.
  - TX path uses one per-thread aggregated queue feeding hardware TXQs; reserved descriptor accounting and stop/wake thresholds protect against ring exhaustion.
  - Multi-IRQ support changes queue-vector layout significantly; older DT/ACPI configurations fall back to shared IRQ behavior.
  - PPv2.2+ MAC/PCS/XLG mode changes are coordinated through phylink prepare/config/finish phases and may reprogram COMPHY and GoP blocks.

- **Risks / sharp edges visible in this file:**
  - Heavy dependence on correct thread affinity and per-thread register windows; many comments explicitly rely on migration-disabled contexts (`smp_processor_id()`, `get_cpu()`).
  - Error unwinding is large and fragmented; partial allocation failures in TX/RX queue init and port probe have many cleanup branches and are easy maintenance hazards.
  - Shared vs per-CPU BM mode switching is disruptive: it stops all ports, rebuilds pools, then reopens ports. MTU/XDP changes can therefore have cross-port side effects.
  - Hardware-version branching is pervasive; adding new features or fixes risks PPv2.1/2.2/2.3 regressions if descriptor/register assumptions leak.
  - Flow-control enablement depends on CM3 SRAM/firmware behavior and has timeout/fallback logic; unsupported firmware silently degrades capability.
  - Some legacy/compatibility code paths are intentionally temporary or workaround-driven, especially ACPI non-phylink startup and old DT IRQ naming support.

- **Study notes:**
  - Read this file as layered subsystems: MMIO helpers -> BM/pool management -> queue setup -> RX/TX datapath -> IRQ/NAPI -> phylink/MAC -> probe/remove.
  - Track `struct mvpp2`, `struct mvpp2_port`, `struct mvpp2_rx_queue`, `struct mvpp2_tx_queue`, and `struct mvpp2_txq_pcpu` first; most routines manipulate one of these.
  - For correctness analysis, focus on:
    1. RX buffer ownership transitions between BM/page_pool/skb/XDP.
    2. TX descriptor reservation/accounting across aggregated and per-queue rings.
    3. Mode transitions: MTU changes, XDP attach/detach, phylink interface reconfiguration.
    4. IRQ topology differences between single/shared and multi/private queue-vector setups.
  - Parser/classifier/RSS details are only called from here; their policy logic lives elsewhere.
