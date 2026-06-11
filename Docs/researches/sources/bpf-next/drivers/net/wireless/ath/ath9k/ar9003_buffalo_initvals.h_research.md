# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_buffalo_initvals.h

Source group: `group-002755-89045006368c`
Grouped report: `Docs/researches/groups/group-002755-89045006368c_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_buffalo_initvals.h`
Purpose: board/vendor-specific transmit gain table override for Buffalo-branded AR9300 hardware.

Important symbols/configuration:
- Single table: `ar9300Modes_high_power_tx_gain_table_buffalo[][5]`.
- Same mode layout as the generic initval headers: `[addr, 5G_HT20, 5G_HT40, 2G_HT40, 2G_HT20]`.
- Covers the same gain-programming address range as generic AR9300 TX gain tables (`0x0000a2dc` onward, plus path-specific radio registers like `0x00016044/48/68`).

Dependencies/integration role:
- Meant to be selected instead of a generic high-power table by board-specific init code elsewhere.
- Data-only; depends only on `u32`.

Risks:
- Extremely narrow scope: if selection logic is wrong, board tuning falls back to incompatible generic values or vice versa.
- Differences are subtle and register-dense, so regressions are hard to spot without RF behavior changes.

Study notes:
- Best compared directly against generic high-power/high-ob tables to isolate Buffalo-specific RF tuning deltas.
- This file is a specialization layer, not a standalone init sequence.
