# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar953x_initvals.h

Source group: `group-002759-e4b0fe8b4196`
Grouped report: `Docs/researches/groups/group-002759-e4b0fe8b4196_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar953x_initvals.h`
- Purpose: register-init data header for QCA953x revisions `1p0`, `1p1`, and `2p0`; it provides MAC/baseband/radio core tables plus mode-specific postambles and RX/TX gain tables used during ath9k hardware bring-up.
- Important symbols: alias macros reuse older families’ data (`ar9300_2p2_*`, `ar955x_1p0_*`) for shared MAC/SOC/RX-gain pieces; native tables include `qca953x_1p0_mac_core`, `*_baseband_core`, `*_radio_core`, `*_baseband_postamble`, `*_radio_postamble`, and multiple TX gain variants (`*_modes_xpa_tx_gain_table`, `*_modes_no_xpa_tx_gain_table`, low-power/no-XPA, and 2p0 replacements).
- Dependencies: depends on other initval headers defining aliased symbols; all tables are raw `u32` register/value matrices with either `[2]`, `[5]`, or `[3]/[9]`-style layouts encoded by convention.
- Integration role: these arrays are typically selected by chip revision and RF frontend configuration, then streamed into device registers by ath9k init/calibration code. The `*_postamble` tables encode per-band/per-channel-width overrides after core programming.
- Risks: almost all values are opaque hardware constants, so accidental edits are hard to validate locally; table dimensions vary by semantic meaning, so consumers must know exact column ordering; revision-specific TX gain tables are easy to mismatch with board design (`xpa`, `no_xpa`, low-power).
- Study notes: `2p0` introduces more native RX gain bounds/tables and diverges from `1p0/1p1`; many shared aliases point back to `ar955x`, making that header the best comparison source for understanding inheritance vs customization.
