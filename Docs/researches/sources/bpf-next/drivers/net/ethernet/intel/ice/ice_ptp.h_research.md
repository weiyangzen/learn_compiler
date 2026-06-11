# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_ptp.h

Source group: `group-002503-ce86b42187a4`
Grouped report: `Docs/researches/groups/group-002503-ce86b42187a4_research.md`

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
