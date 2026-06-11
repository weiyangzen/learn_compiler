## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_ptp.c`
Purpose: core PTP/PHC implementation for the Intel `ice` driver. It owns clock registration, timestamp mode control, Tx/Rx timestamp handling, GPIO/PTP pin features (`EXTTS`, `PEROUT`), cross-timestamp capture, periodic PHC cache maintenance, and reset/rebuild sequencing across MAC families (`E810`, `E830`, generic `E82x`/`E825`).

Important symbols/configuration:
- Static pin topology tables: `ice_pin_desc_e82x`, `ice_pin_desc_e825c`, `ice_pin_desc_e810`, `ice_pin_desc_dpll`, plus user-facing pin name tables.
- Tx timestamp state machine: `ice_ptp_alloc_tx_tracker`, `ice_ptp_request_ts`, `ice_ptp_process_tx_tstamp`, `ice_ptp_req_tx_single_tstamp`, `ice_ptp_complete_tx_single_tstamp`, `ice_ptp_flush_tx_tracker`, `ice_ptp_mark_tx_tracker_stale`.
- PHC time conversion/cache: `ice_ptp_read_src_clk_reg`, `ice_ptp_extend_32b_ts`, `ice_ptp_extend_40b_ts`, `ice_ptp_update_cached_phctime`, `ice_ptp_reset_cached_phctime`, `ice_ptp_get_rx_hwts`.
- PTP clock ops exported via `ptp_clock_info`: `ice_ptp_adjfine`, `ice_ptp_adjtime`, `ice_ptp_gettimex64`, `ice_ptp_settime64`, `ice_ptp_gpio_enable`, `ice_verify_pin`, optional `ice_ptp_getcrosststamp`.
- Reset/rebuild lifecycle: `ice_ptp_prepare_for_reset`, `ice_ptp_rebuild_owner`, `ice_ptp_rebuild`, `ice_ptp_init`, `ice_ptp_release`.
- Per-MAC branching is pervasive and drives interrupt mode, PHY startup, pin capabilities, cross-timestamp support, and timestamp-ready semantics.

Dependencies:
- Linux PTP kernel APIs: `ptp_clock_register`, `ptp_clock_event`, `get_device_system_crosststamp`, `ptp_read_system_prets/postts`.
- Driver/hardware helpers from other `ice` files: register access (`rd32`, `wr32`, `rd64`, `ice_flush`), PHY/PTP programming (`ice_ptp_init_time`, `ice_ptp_adj_clock`, `ice_get_phy_tx_tstamp_ready`, `ice_start_phy_timer_*`, `ice_phy_cfg_intr_*`, `ice_tspll_*`), and PF/VSI/port helpers.
- Concurrency primitives: spinlocks, mutexes, delayed kthread work, IRQ synchronization, bitmaps, jiffies timeouts.

Integration role:
- Acts as the bridge between the generic Linux PTP subsystem and hardware-specific timestamp/clock blocks.
- Shares one controlling PF/clock (`adapter->ctrl_pf`) across related PFs; non-owner PFs still join the port list and can participate in timestamp processing depending on `tx_interrupt_mode`.
- Feeds Rx rings with cached PHC time so fast-path receive can extend 32-bit hardware timestamps without touching PF state.

Risks:
- Timestamp extension depends on the cached PHC time staying fresh; stale cache causes discarded or potentially wrong timestamps, and the code explicitly warns after >2s gaps.
- Several correctness paths rely on subtle locking/state transitions (`tx->init`, `calibrating`, `ICE_CFG_BUSY`, reset state, `last_ll_ts_idx_read`).
- E810 low-latency timestamp flow is distinct from bitmap-based PHY flows; bugs here would be hardware-family-specific and hard to notice.
- `ice_ptp_reset_cached_phctime()` only marks `pf->ptp.port.tx` stale directly; multi-port ownership behavior must be understood from surrounding code before assuming all outstanding timestamps are covered.
- Rebuild path for secondary PFs has a visible `TODO`, so reset behavior across multi-PF topologies is intentionally incomplete in this excerpt.

Study notes:
- Read in layers: timestamp conversion/cache first, then Tx tracker lifecycle, then PHC ops, then reset/rebuild.
- Pay attention to where the code chooses owner-only vs per-PF behavior: `ice_ptp_init_tx_interrupt_mode`, `ice_ptp_process_ts`, `ice_ptp_ts_irq`, `ice_ptp_prepare_rebuild_sec`.
- The file is effectively the policy layer; most hardware math/programming details are delegated to lower-level helpers and constant tables elsewhere.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_ptp.h`
Purpose: public/internal interface and data model for the driver’s PTP support. It defines the Tx timestamp tracker, per-port/per-PF PTP state, pin metadata, state enums, register-index macros, and feature-gated exported APIs.

Important symbols/configuration:
- `struct ice_tx_tstamp`: one outstanding Tx request with `skb`, request start time, and optional cached raw timestamp.
- `struct ice_ptp_tx`: bitmap-based slot allocator/tracker with `in_use`, `stale`, hardware block/offset mapping, ready-bitmap capability flag, and low-latency last-read index.
- `struct ice_ptp_port`: per-port wrapper adding delayed offset-validation work, PHY-start mutex, link state, FIFO retry state, and logical port number.
- `struct ice_ptp`: top-level PF PTP context with state machine, periodic work, cached PHC time, pin config arrays, saved `perout`/`extts` requests, `ptp_clock_info`, clock handle, timestamp config, and accounting counters.
- Enums/macros encode hardware model exposed upward: `enum ice_ptp_tx_interrupt`, `enum ice_ptp_state`, `enum ice_ptp_pin`, `INDEX_PER_PORT_E82X`, `ICE_PTP_TS_VALID`, `GLTSYN_*` indexed register macros.

Dependencies:
- Linux headers `ptp_clock_kernel.h` and `kthread.h`.
- Hardware-facing definitions from `ice_ptp_hw.h`.
- Opaque external driver types (`struct ice_pf`, `struct ice_pkt_ctx`, Rx descriptor union, reset enum, netdev/hwtstamp types).

Integration role:
- Central contract between the PTP implementation and the rest of the driver.
- Exposes PTP entry points to netdev, IRQ, reset, Rx, and init/release paths.
- Uses compile-time feature gating: when `CONFIG_PTP_1588_CLOCK` is disabled, all APIs collapse to harmless stubs returning unsupported/no-op values.

Risks:
- Bitfield-heavy `struct ice_ptp_tx` and pointer-rich `struct ice_ptp` make lifecycle ordering important; callers must respect `init`/state transitions.
- The comments describe shared timestamp blocks and per-family partitioning; misuse of `block`, `offset`, or `len` would create silent slot collisions across ports.
- Stubbed-out builds change behavior substantially; consumers must not assume PTP always exists.

Study notes:
- This header is the best map for the implementation file: data ownership is explicit here.
- The compile-time stub section is important for understanding linkability and what higher layers can safely call unconditionally.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_ptp_consts.h`
Purpose: hardware constant tables for PTP-capable PHY/MAC families, especially ETH56G and E82x timing calibration. This is calibration/config data, not control logic.

Important symbols/configuration:
- `eth56g_phy_res`: base addresses and strides for ETH56G PTP/XPCS/MAC/GPCS register spaces.
- `eth56g_mac_cfg`: per-link-speed MAC timing/offset configuration for ETH56G, including block timing, mode selectors, marker/codeword delays, Tx/Rx offsets, and one-step timing adjustments.
- `e82x_time_ref`: reference-clock-dependent PLL frequency and nominal increment values for source clock programming.
- `e822_vernier`: per-link-speed Vernier calibration constants for E82x, including PAR/PCS/reed-solomon gearbox clocks, fixed delays, and divisors.

Dependencies:
- Relies on struct/enum definitions from headers not shown here, such as `ice_phy_reg_info_eth56g`, `ice_eth56g_mac_reg_cfg`, `ice_time_ref_info_e82x`, `ice_vernier_info_e82x`, and speed/resource enums.
- Consumed by lower-level PTP hardware programming code, not by the high-level control path directly shown in `ice_ptp.c`.

Integration role:
- Supplies the numeric hardware model that PHY/MAC setup code needs to compute timestamp offsets and clock increments correctly across speeds and reference inputs.
- Separates device characterization data from runtime control logic, which makes family/speed support table-driven.

Risks:
- These are hard-coded silicon-specific values; any mismatch against actual hardware stepping/spec would create systematic timestamp bias rather than obvious failures.
- Arrays are indexed by enums, so enum/table drift is a maintenance hazard.
- The file defines non-`static` `const` objects in a header; correctness depends on how it is included/compiled elsewhere.

Study notes:
- Treat this as the calibration database behind the higher-level APIs.
- If researching timestamp accuracy issues, correlate runtime path in `ice_ptp.c` with the specific speed/reference entries used here.
