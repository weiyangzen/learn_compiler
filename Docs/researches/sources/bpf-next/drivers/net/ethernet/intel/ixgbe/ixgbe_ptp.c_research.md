# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_ptp.c

Source group: `group-002522-a61b001cc953`
Grouped report: `Docs/researches/groups/group-002522-a61b001cc953_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_ptp.c`
- Purpose: Precision Time Protocol support for ixgbe MAC variants, including PHC registration, cyclecounter/timecounter setup, hardware timestamp mode control, PPS/SDP output, overflow handling, and TX/RX timestamp retrieval.
- Important symbols: per-MAC timing constants (`IXGBE_INCVAL_*`, `IXGBE_X550_BASE_PERIOD`, `IXGBE_E610_BASE_PERIOD`); cyclecounter readers `ixgbe_ptp_read_82599` and `ixgbe_ptp_read_X550`; frequency adjustment paths `ixgbe_ptp_adjfine_82599` and `ixgbe_ptp_adjfine_X550`; timestamp-mode setup `ixgbe_ptp_set_timestamp_mode`; lifecycle functions `ixgbe_ptp_init`, `ixgbe_ptp_reset`, `ixgbe_ptp_suspend`, `ixgbe_ptp_stop`; hang detectors `ixgbe_ptp_rx_hang` and `ixgbe_ptp_tx_hang`.
- Dependencies/config: relies on Linux PTP core (`ptp_clock_*`, `timecounter`, `cyclecounter`), net timestamping config types, workqueues, and ixgbe MMIO registers; behavior is strongly split between 82599/X540 fixed-point counters and X550+/e610 “seconds/nanoseconds or cycles” format.
- Integration role: bridges NIC timestamp hardware into Linux PHC and packet timestamp APIs. It also manages hardware mode switches that affect packet receive/transmit classification and SDP-based PPS signaling.
- Risks: correctness depends on matching cyclecounter math to MAC family and link speed; some devices require periodic overflow reads; RX/TX hang recovery clears latched timestamps and may drop pending timestamp delivery; mode negotiation intentionally broadens some requested filters to what hardware can actually do.
- Study notes: the top file comments are essential: they explain why the driver uses different scaling models for older vs newer MACs. Follow the lifecycle as `create_clock -> start_cyclecounter -> init_systime -> hwtstamp mode`.
