# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_2p2_initvals.h

Source group: `group-002755-89045006368c`
Grouped report: `Docs/researches/groups/group-002755-89045006368c_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_2p2_initvals.h`
Purpose: revision-specific register programming tables for AR9003 2.2 hardware. This file is data-only; it supplies canned MAC/baseband/radio/SoC/PCIe values used during bring-up and mode changes.

Important symbols/configuration:
- Tables are grouped by subsystem and phase: `*_core`, `*_preamble`, `*_postamble`, plus special cases like `*_fast_clock_*`, `*_dfs_channel`, and Japan-only TX FIR coefficients.
- Most mode-dependent tables are `[addr, 5G_HT20, 5G_HT40, 2G_HT40, 2G_HT20]`; others are `[addr, allmodes]` or `[addr, 5G, 2G]`.
- TX gain profile variants are explicit and numerous: `ar9300Modes_lowest_ob_db_tx_gain_table_2p2`, `*_high_power_*`, `*_high_ob_db_*`, `*_mixed_ob_db_*`, `*_type5_*`, `*_low_ob_db_*`.
- RX gain has two distinct variants: `ar9300Common_rx_gain_table_2p2` and `ar9300Common_wo_xlna_rx_gain_table_2p2`.
- Repeated address blocks like `0x160xx/0x164xx/0x168xx` and `0xa2xx/0xb2xx/0xc2xx` indicate per-chain/per-path replication.

Dependencies/integration role:
- Depends only on `u32` typedefs and whichever init code includes this header.
- Integration is by table selection elsewhere in ath9k: chip revision, band, bandwidth, gain profile, board settings, and special channel cases determine which array gets pushed into hardware registers.

Risks:
- Entirely opaque magic numbers; correctness depends on exact table selection and ordering.
- Large duplicated regions make manual edits error-prone.
- No local validation of address/value consistency, so a bad entry silently misprograms RF/baseband state.

Study notes:
- Read this as a hardware data manifest, not algorithmic code.
- The most useful mental model is “subsystem + phase + mode matrix”.
- Compare the TX gain tables against each other to see which addresses encode board/power profile differences versus shared defaults.
