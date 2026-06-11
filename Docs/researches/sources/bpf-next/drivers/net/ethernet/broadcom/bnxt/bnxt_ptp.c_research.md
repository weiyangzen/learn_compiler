# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_ptp.c

Source group: `group-002414-c0f6414ac788`
Grouped report: `Docs/researches/groups/group-002414-c0f6414ac788_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_ptp.c`
- Purpose: implements PHC/PTP clock support, RX/TX timestamp configuration, PPS pin handling, and timecounter/refclk management for BNXT hardware.
- Important symbols/config: `bnxt_ptp_init()`, `bnxt_ptp_clear()`, `bnxt_hwtstamp_set()/get()`, `bnxt_ptp_cfg_tstamp_filters()`, `bnxt_ptp_pps_event()`, `bnxt_tx_ts_cmp()`, `bnxt_ptp_ts_aux_work()`, and the static `bnxt_ptp_caps` `ptp_clock_info`.
- Dependencies: PTP kernel APIs, timecounter/cyclecounter, HWRM PTP/MAC/TS queries, PCI/PTM on x86, and driver-specific refclk register mapping.
- Integration role: bridges hardware timestamping to both ethtool (`get_ts_info`, timestamp stats) and socket timestamping; supports two clock models, direct RTC-backed mode and timecounter-based mode, depending on hardware.
- Risks: heavy synchronization around `ptp_lock`, TX timestamp ring bookkeeping, and firmware reset interactions. Refclk extension from 32b to 48b and periodic overflow handling are subtle and easy to break.
- Study notes: separate the code into four concerns: clock read/adjust/set, HWTSTAMP filter programming, TX timestamp completion workflow, and PPS/pin configuration.
