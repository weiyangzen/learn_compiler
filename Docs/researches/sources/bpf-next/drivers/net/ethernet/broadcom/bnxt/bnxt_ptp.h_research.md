# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_ptp.h

Source group: `group-002414-c0f6414ac788`
Grouped report: `Docs/researches/groups/group-002414-c0f6414ac788_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_ptp.h`
- Purpose: declares the BNXT PTP state structure, constants, inline conversion helpers, and public PTP entry points.
- Important symbols/config: `struct bnxt_ptp_cfg`, `struct bnxt_ptp_tx_req`, `struct bnxt_pps`, `struct bnxt_ptp_stats`; timing constants like `BNXT_PTP_DFLT_TX_TMO`, `BNXT_HI_TIMER_SHIFT`; helper macros for PPS event decoding and TX timestamp ring progression.
- Dependencies: kernel PTP/timecounter headers plus core driver types.
- Integration role: defines the persistent PTP state shared by datapath, async event handling, and ethtool/timestamp control paths.
- Risks: state fields are concurrency-sensitive (`tx_avail`, `txts_prod/cons`, `old_time`, `ptp_lock`); inline `bnxt_extend_cycles_32b_to_48b()` assumes regular refresh of `old_time`.
- Study notes: read this before `bnxt_ptp.c`; it explains the driver’s timestamp ring model and the two-stage cycle-to-time conversion helpers.
