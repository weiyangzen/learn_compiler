# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_rtt.c

Source group: `group-002757-0263cfbacc03`
Grouped report: `Docs/researches/groups/group-002757-0263cfbacc03_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_rtt.c`
- Purpose: implements RTT (Radio Retention Table) save/restore support for calibration state across resets/sleep on supported builds.
- Important symbols: `ar9003_hw_rtt_enable()`, `_disable()`, `_set_mask()`, `_force_restore()`, `_load_hist()`, `_fill_hist()`, `_clear_hist()`, and `_restore()` make up the public flow. Internally, `_load_hist_entry()` and `_fill_hist_entry()` perform table SW interface transactions, and `_patch_rtt()` rewrites one retained entry when peak-detector calibration data is present.
- Dependencies: `ar9003_phy.h` RTT and AGC register fields, core RF-bus helpers (`ath9k_hw_rfbus_req()` / `_done()`), calibration storage in `ah->caldata`, and flag bits like `SW_PKDET_DONE`/`RTT_DONE`.
- Integration role: this is a persistence helper for RF calibration data. It loads retained table entries into hardware before a forced radio restore, or extracts current hardware values back into `caldata` after calibration.
- Risks: timeout handling is mostly silent; failed reads return sentinel `0x0bad0bad`; `ar9003_hw_patch_rtt()` only adjusts entry 5 for chains 0/1; restore behavior depends on exact calibration flags and uses magic masks `0x30`/`0x10`.
- Study notes: the critical path is `ar9003_hw_rtt_restore()`: optional CALDAC override setup, enable RTT, select mask, acquire RF bus, load saved history, force restore, then release RF bus and disable RTT.
