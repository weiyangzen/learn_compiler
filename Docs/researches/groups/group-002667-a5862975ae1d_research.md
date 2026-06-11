## `sources/bpf-next/drivers/net/ethernet/ti/cpts.c`
- Purpose: TI CPTS/PTP hardware clock driver. It reads timestamp FIFO events, exposes a PHC via `ptp_clock_info`, and matches RX/TX packet timestamps to PTP packets.
- Important symbols: `cpts_fifo_read()` drains hardware events into a software pool; `cpts_update_cur_time()` forces `TS_PUSH` and synchronizes system/PHC reads; `cpts_ptp_*` implement PHC adjust/get/set; `cpts_rx_timestamp()` and `cpts_tx_timestamp()` classify PTP packets and attach hardware timestamps.
- Configuration/state: event recycling uses `CPTS_MAX_EVENTS`, `CPTS_EVENT_RX_TX_TIMEOUT`, `ov_check_period`; clock conversion uses `cyclecounter`/`timecounter`, `cc.mult`, `cc.shift`, and DT overrides `cpts_clock_mult`/`cpts_clock_shift`.
- Dependencies: Linux PTP core, `ptp_classify_raw()`/`ptp_parse_header()`, `clk_*`, device tree clock mux/provider helpers, skb timestamp APIs, and the register layout/macros from `cpts.h`.
- Integration role: shared timestamp engine for TI Ethernet MACs; exported helpers let another driver create/register the CPTS instance and call RX/TX timestamp hooks and interrupt handling.
- Risks: matching TX/RX timestamps depends on `message_type + sequence_id + event_type`, so delayed/missing FIFO events can leave stale queue entries; code mixes IRQ-driven and poll-driven modes; `cpts_find_ts()` takes `ev_type` but does not use it directly, relying on the encoded `skb_mtype_seqid`.
- Study notes: the critical flow is `TS_PUSH -> cur_timestamp -> timecounter_read()` for PHC time and `event FIFO -> cpts->events -> skb matching` for packet timestamps.

## `sources/bpf-next/drivers/net/ethernet/ti/cpts.h`
- Purpose: public CPTS register definitions, bitfields, core structs, and exported API/stub layer.
- Important symbols: `struct cpsw_cpts` is the MMIO layout; `struct cpts_event` and `struct cpts` hold FIFO, PHC, tx queue, and clock state; event types are `CPTS_EV_*`.
- Configuration: gated by `CONFIG_TI_CPTS`; non-enabled builds get inline no-op stubs so MAC drivers can compile without CPTS support.
- Dependencies: Linux clock, device tree, PTP, timecounter, skb, and ptp-classification headers.
- Integration role: contract between CPTS core and MAC drivers. `cpts_can_timestamp()`, `cpts_set_irqpoll()`, `cpts_create()/register()` are the main integration points.
- Risks: `struct cpts` exposes a lot of mutable shared state, so callers must respect locking expectations from the implementation; register/bitfield correctness is ABI-relevant for the hardware block.
- Study notes: this header is the map needed to understand all CPTS register accesses and the compile-time fallback behavior.

## `sources/bpf-next/drivers/net/ethernet/ti/davinci_cpdma.c`
- Purpose: TI CPDMA controller/channel/descriptor implementation for EMAC-class devices.
- Important symbols: `struct cpdma_ctlr`, `struct cpdma_chan`, `struct cpdma_desc_pool`; controller lifecycle is `cpdma_ctlr_create/start/stop/destroy`; data path is `cpdma_chan_submit*()` and `cpdma_chan_process()`.
- Configuration/state: descriptor pool can use on-chip RAM or coherent DDR; `has_ext_regs` enables shaper/control register access; TX/RX descriptor counts are split across channels and can be reweighted via `cpdma_chan_set_weight()`.
- Dependencies: DMA mapping API, `gen_pool`, MMIO register macros, and public definitions from `davinci_cpdma.h`.
- Integration role: generic DMA engine used by TI EMAC drivers. The MAC owns callbacks (`cpdma_handler_fn`) and channel setup while this file manages descriptors, teardown, and interrupt state.
- Risks: teardown and reset paths rely on polling loops with `udelay()`; rate limiting requires channels to be configured in contiguous order from the lowest TX channel; descriptor pool free API ignores `num_desc` and effectively frees one descriptor at a time, which matches current use but is easy to misuse.
- Study notes: the core invariant is “channel queue head/tail mirrors hardware descriptor chain”; EOQ recovery in `__cpdma_chan_submit()` is the key recovery path after hardware stops at end-of-queue.

## `sources/bpf-next/drivers/net/ethernet/ti/davinci_cpdma.h`
- Purpose: CPDMA public API, controller parameters, stats, and control enum.
- Important symbols: `struct cpdma_params` describes register windows, descriptor memory, channel count, and extended-register support; `struct cpdma_chan_stats` exposes queue/teardown counters; `enum cpdma_control` names extended control/status fields.
- Configuration: `CPDMA_MAX_CHANNELS` is `BITS_PER_LONG`; RX status helpers include `CPDMA_RX_SOURCE_PORT()` and `CPDMA_RX_VLAN_ENCAP`.
- Dependencies: Linux `device`, DMA types, and callers that provide MMIO bases and callbacks.
- Integration role: consumed by `davinci_emac.c` and other TI MAC drivers to create controllers/channels and control rates, weights, IRQs, and descriptor counts.
- Risks: public API exposes low-level control sequencing requirements not encoded in types, especially around active/idle states and TX-only rate shaping.
- Study notes: this header is enough to identify what the MAC driver is expected to supply versus what CPDMA owns internally.

## `sources/bpf-next/drivers/net/ethernet/ti/davinci_emac.c`
- Purpose: legacy DaVinci EMAC network driver built on CPDMA, PHYLIB, NAPI, and SoC-specific interrupt/control registers.
- Important symbols: `struct emac_priv` holds MAC/DMA/PHY/runtime-PM state; `emac_dev_open()/stop()` perform device lifecycle; `emac_poll()` handles TX/RX/error processing; `emac_dev_xmit()` pushes skb data into CPDMA.
- Configuration: many `EMAC_DEF_*` constants set RX filtering, descriptor counts, queue/channel defaults, minimum packet size, and pacing/coalescing defaults; OF parsing builds `emac_platform_data`.
- Dependencies: `davinci_cpdma`, PHYLIB, OF MDIO/fixed-link helpers, runtime PM, ethtool, platform resources, and SoC-specific control registers.
- Integration role: top-level netdev driver for older TI EMAC hardware. It wires together MAC registers, CPDMA channels, IRQs, PHY management, and multicast/promiscuous filtering.
- Risks: open/rollback/free-IRQ paths are intricate and differ between OF and non-OF cases; TX timeout recovery tears down and restarts only the TX channel; multicast hash programming is software-maintained and sensitive to address-count edge cases.
- Study notes: to understand runtime behavior, follow `probe -> cpdma setup -> ndo_open -> RX buffer prepost -> IRQ/NAPI -> cpdma_chan_process callbacks`. `emac_hw_enable()` is the main MAC register bring-up path.

## `sources/bpf-next/drivers/net/ethernet/ti/davinci_mdio.c`
- Purpose: DaVinci/CPSW MDIO bus driver with both normal controller mode and manual bitbang mode for newer SoCs.
- Important symbols: `struct davinci_mdio_data`; hardware accessors `davinci_mdio_read()/write()`; manual-mode callbacks `davinci_set_mdc/mdio_*`; reset/common init in `davinci_mdio_common_reset()`.
- Configuration: DT requires `bus_freq`; OF match data can set autosuspend delay; `k3_mdio_socinfo` forces `manual_mode` on several K3 families.
- Dependencies: MII bus core, PHYLIB, `mdio-bitbang`, runtime PM, clock framework, OF MDIO registration, and controller register layout in `struct davinci_mdio_regs`.
- Integration role: shared MDIO provider for TI Ethernet controllers. It registers an `mii_bus`, scans/creates PHYs, and hides controller quirks from MAC drivers.
- Risks: access paths depend on PM runtime for every transaction; `wait_for_user_access()` includes controller re-enable recovery because EMAC soft reset may clobber MDIO state; DT child-PHY handling changes scan behavior via `skip_scan`.
- Study notes: there are effectively two buses here: a native user-access bus and a mdiobb-based bus using the same hardware pins in manual mode.

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icss_iep.c`
- Purpose: ICSSG IEP/PTP clock driver for TI industrial Ethernet blocks, including PHC, PPS, perout, external timestamp capture, and SoC-specific register maps.
- Important symbols: `icss_iep_gettime()/settime()`, `icss_iep_ptp_*`, `icss_iep_perout_enable_hw()`, `icss_iep_pps_enable()`, `icss_iep_extts_enable()`, and client acquisition helpers `icss_iep_get()/put()`.
- Configuration: platform data tables (`am654`, `am57xx`, `am335x`) define register offsets and feature flags such as 64-bit counter, slow compensation, and shadow mode; compare/sync registers drive PPS/perout.
- Dependencies: PTP core, regmap, direct MMIO for time-critical reads/writes, clocks, OF platform probing, workqueues, and IRQ handling for compare events.
- Integration role: reusable IEP timer service for ICSSG firmware and Ethernet drivers. It can operate standalone, or delegate clock operations to firmware-specific callbacks via `struct icss_iep_clockops`.
- Risks: `icss_iep_ptp_adjfine()` computes `cyc_count /= ppb` with no visible zero-ppb fast path, so neutral frequency adjustments need careful scrutiny; PPS/perout state is mutually exclusive and serialized by `ptp_clk_mutex`; timing-sensitive code intentionally bypasses regmap in places.
- Study notes: separate the “raw counter/compensation engine” from the “PTP-facing features.” Shadow mode is only enabled when a `cycle_time_ns` is supplied.

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icss_iep.h`
- Purpose: public ICSS IEP interface, register index enum, platform-data schema, clock-op callback contract, and driver-owned state structure.
- Important symbols: `struct icss_iep_plat_data`, `struct icss_iep`, and `struct icss_iep_clockops`; exported APIs cover acquisition, init/exit, raw counter reads, PHC index lookup, and firmware-only init.
- Configuration: register access is abstracted through `reg_offs[ICSS_IEP_MAX_REGS]` plus `flags`, allowing SoC-specific layouts without changing callers.
- Dependencies: mutex, regmap, PTP kernel API.
- Integration role: glue between ICSS IEP core and PRU Ethernet/firmware users.
- Risks: `struct icss_iep` mixes public-facing state and internal runtime flags; callers using callback ops must provide behavior consistent with the core’s PPS/perout/extts assumptions.
- Study notes: this header is the contract for both Linux-side PTP users and firmware-assisted clock backends.

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_classifier.c`
- Purpose: programs ICSSG MII-RT classifier/filter tables for default RX policy, multicast filtering, promiscuous mode, SAV checks, and HSR/PRP PTP frame classification.
- Important symbols: FT1 helpers for destination-address filtering, FT3 helpers for HSR/PRP EtherType detection, RX classifier gate/OR/AND programming, and exported setup routines like `icssg_class_default()` and `icssg_ft3_hsr_configurations()`.
- Configuration: slice-specific register offsets live in `offs[]`; FT1 has 8 slots, FT3 has 16 slots, and SR1 mode uses `ICSSG_NUM_CLASSIFIERS_IN_USE` classifiers.
- Dependencies: regmap, Ethernet address helpers, and `icssg_prueth.h` for PRUETH/HSR-PRP mode definitions.
- Integration role: common classifier programming layer used by ICSSG Ethernet driver setup paths to push MAC/multicast/filter policy into firmware-visible hardware tables.
- Risks: programming is heavily table/offset driven and easy to misconfigure; multicast handling has only 8 FT1 slots and falls back to all-multicast when exhausted; some functions assume SR1-specific classifier topology.
- Study notes: the main model is “FT1/FT3 produce match bits, RX_CLASS consumes them through OR/AND selectors, gates decide forwarding/bypass.”

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_common.c`
- Purpose: shared ICSSG Ethernet datapath support for DMA channel setup/cleanup, NAPI TX/RX processing, SKB/XDP/AF_XDP transmit and receive, hardware timestamp handling, and suspend/resume helpers.
- Important symbols: TX/RX channel lifecycle (`prueth_init_tx_chns()`, `prueth_init_rx_chns()`, cleanup/reset helpers), datapath (`icssg_ndo_start_xmit()`, `emac_tx_complete_packets()`, `emac_rx_packet()`, `emac_rx_packet_zc()`), XDP helpers, and timestamp conversion via `icssg_ts_to_ns()`.
- Configuration: uses K3 UDMA glue and CPPI5 host descriptors, page pools for normal RX, XSK pools for zero-copy RX/TX, multiple TX channels/flows, and firmware-specific timestamp formats (`SR1` vs non-`SR1`).
- Dependencies: `k3_udma_glue`, `k3_cppi_desc_pool`, page_pool, XDP/AF_XDP, remoteproc/PRUSS APIs, PHY/OF helpers, and `icssg_prueth.h`.
- Integration role: shared implementation layer underneath ICSSG netdev drivers. It centralizes queueing, completion, refill, timestamping, and common netdev ops helpers.
- Risks: memory ownership is complex across skb, page_pool pages, XDP frames, and XSK buffers; queue-stop/wake behavior depends on descriptor pool accounting; TX timestamp cookie management is finite and can temporarily reject more hardware timestamp requests.
- Study notes: the important split is normal RX/TX versus zero-copy RX/TX. Follow descriptor ownership carefully: descriptor pool object, DMA mapping, software metadata (`struct prueth_swdata`), then completion/free path.
