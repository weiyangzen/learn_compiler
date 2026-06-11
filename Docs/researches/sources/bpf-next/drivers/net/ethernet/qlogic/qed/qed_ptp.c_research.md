# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_ptp.c

Source group: `group-002621-a6b3fa77c09a`
Grouped report: `Docs/researches/groups/group-002621-a6b3fa77c09a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_ptp.c`
- Purpose: implements hardware PTP control for QED Ethernet: resource locking, RX/TX timestamp reads, PHC reads, packet filter programming, frequency adjustment, and global enable/disable.
- Important symbols: port-to-lock mapper `qed_ptcdev_to_resc()`, lock helpers `qed_ptp_res_lock()/unlock()`, timestamp readers `qed_ptp_hw_read_rx_ts()/read_tx_ts()/read_cc()`, filter configurator `qed_ptp_hw_cfg_filters()`, frequency adjustment `qed_ptp_hw_adjfreq()`, and exported ops table `qed_ptp_ops_pass`.
- Dependencies: MCP resource lock API, PTT register access, hardware revision checks (`QED_IS_BB_B0`, `QED_IS_AH`), and a dense set of PTP-related register macros from `qed_reg_addr.h`.
- Integration role: this is the hardware-facing backend for `qed_eth_ptp_ops`, translating user/PTP stack requests into NIG/TSGEN programming.
- Risks: only one PF per port may own the PTP block; fallback ownership rules for older MFW are encoded here and can return `-EBUSY`. `qed_ptp_hw_adjfreq()` performs approximation math with several rounding heuristics; behavior is deliberate but nontrivial to audit. The enable path stores a long-lived `p_ptp_ptt`, so disable/cleanup ordering matters.
- Study notes: timestamp validity is driven by a bit in `*_BUF_SEQID`; successful reads explicitly reset that register to arm the next sample. Filter programming reuses one `enable_cfg`/`rule_mask` scheme for both RX and TX, with TX optionally disabled independently.
