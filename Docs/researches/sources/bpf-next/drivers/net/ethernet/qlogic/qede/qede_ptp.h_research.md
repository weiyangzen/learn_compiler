# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qede/qede_ptp.h

Source group: `group-002624-a707cbb9c36a`
Grouped report: `Docs/researches/groups/group-002624-a707cbb9c36a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qede/qede_ptp.h`
- Purpose: public PTP interface for the rest of the `qede` driver, exposing enable/disable, hwtstamp ioctl handlers, Tx/Rx timestamp helpers, and the Rx timestamp-recording inline.
- Important symbols: prototypes for `qede_ptp_enable()`, `qede_ptp_disable()`, `qede_hwtstamp_get()`, `qede_hwtstamp_set()`, `qede_ptp_tx_ts()`, `qede_ptp_rx_ts()`, and `qede_ptp_get_ts_info()`.
- Integration role: included by `qede_fp.c` and `qede_main.c`; Tx path calls `qede_ptp_tx_ts()` when `SKBTX_HW_TSTAMP` is requested, and Rx completion path uses `qede_ptp_record_rx_ts()` to conditionally attach a hardware Rx timestamp.
- Inline logic: `qede_ptp_record_rx_ts()` checks CQE parser flags for `TIMESTAMPRECORDED` and `TIMESYNCPKT`. It only calls into `qede_ptp_rx_ts()` for packets the firmware marked as time-sync packets, otherwise it logs an informational diagnostic.
- Dependencies: relies on `qede.h` for `union eth_rx_cqe`, parser flag bit positions, device logging macros, and `struct qede_dev`.
- Risks and study notes: the inline helper trusts firmware CQE flags, so debugging unexpected timestamp behavior starts with CQE parser bits rather than the PHC code itself.
