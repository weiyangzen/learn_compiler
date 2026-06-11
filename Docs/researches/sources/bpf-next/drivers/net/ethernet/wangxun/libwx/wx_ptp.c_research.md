# Research: sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_ptp.c

Source group: `group-002673-b727bccfbb02`
Grouped report: `Docs/researches/groups/group-002673-b727bccfbb02_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_ptp.c`
Purpose: PTP/PHC support, including cyclecounter/timecounter management, TX/RX hardware timestamping, overflow/watchdog handling, PPS output, and netdev hwtstamp configuration.

Important symbols/configuration:
- Timebase core: `wx_ptp_readtime`, `wx_ptp_read`, `wx_ptp_reset_cyclecounter`, `wx_ptp_reset`, `wx_ptp_timecounter_cyc2time`.
- PTP clock callbacks: `wx_ptp_adjfine`, `wx_ptp_adjtime`, `wx_ptp_gettimex64`, `wx_ptp_settime64`, `wx_ptp_do_aux_work`.
- Timestamp mode/control: `wx_ptp_set_timestamp_mode`, `wx_hwtstamp_get`, `wx_hwtstamp_set`, `wx_ptp_rx_hwtstamp`, TX timestamp helpers and timeout handling.
- PPS/per-out support: `wx_ptp_trigger_calc`, `wx_ptp_setup_sdp`, `wx_ptp_feature_enable`, `wx_ptp_check_pps_event`.
- Device-type/link-speed-specific constants drive increment/shifts (`WX_INCVAL_*`, `WX_INCVAL_SHIFT_*`).

Dependencies:
- Uses `wx_set_pps` from `wx_hw.c` and register access helpers from the common hardware layer.
- Interacts with the TX datapath in `wx_lib.c` via `WX_STATE_PTP_TX_IN_PROGRESS`, `wx->ptp_tx_skb`, and ethtool exposure via `wx_ethtool.c`.

Integration role:
- Bridges hardware timestamp registers to Linux PTP clock and socket timestamp APIs.
- Also maintains driver-visible counters consumed by ethtool (`tx_hwtstamp_*`, `rx_hwtstamp_cleared`).

Risks:
- Timestamping is stateful and split across datapath, watchdog work, and config paths; stale `ptp_tx_skb` or uncleared register-valid bits are explicitly handled as failure cases.
- RX timestamp support distinguishes “enabled” from “timestamp in register”; hardware mode limitations are enforced in `wx_ptp_set_timestamp_mode`.
- Cyclecounter configuration depends on MAC type and link speed; incorrect speed state would distort time.

Study notes:
- The file is careful about concurrency: `seqlock` protects cyclecounter/timecounter updates and conversions.
- `wx_ptp_do_aux_work` is the periodic maintenance hub: TX completion polling, overflow prevention, RX hang clearing, TX hang clearing.
