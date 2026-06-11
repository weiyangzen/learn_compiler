# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9001_initvals.h

Source group: `group-002753-ea22d9a36b78`
Grouped report: `Docs/researches/groups/group-002753-ea22d9a36b78_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9001_initvals.h`
- Purpose: data-only register initialization tables for AR9001-era parts, mainly 9100 and 9160 variants.
- Important symbols:
  - `ar5416Modes_9100` / `ar5416Modes_9160`: per-mode register tables with columns for `5G_HT20`, `5G_HT40`, `2G_HT40`, `2G_HT20`.
  - `ar5416Common_9100` / `ar5416Common_9160`: mode-independent baseline register programming.
  - `ar5416Bank6TPC_9100`: Bank6 transmit-power-control values, split by 5 GHz vs 2 GHz.
  - `ar5416Addac_9100`, `ar5416Addac_9160`, `ar5416Addac_9160_1_1`: ADDAC serial programming sequences, including a rev-specific 9160 1.1 variant.
- Dependencies: consumed through `INIT_INI_ARRAY()` by hardware init code; row/column layout must match `struct ar5416IniArray` accessors like `INI_RA()`.
- Integration role: these tables are the configuration payload selected by `ar9002_hw_init_mode_regs()` for AR9100/AR9160 chips, then written by `ar5008_hw_process_ini()` and related RF setup paths.
- Risks:
  - Pure magic-number content: correctness depends entirely on row order, column meaning, and register semantics staying aligned with driver logic.
  - Duplicate-looking address rows are intentional for serial/packed programming; they are easy to “simplify” incorrectly.
  - `ar5416Addac_9160` vs `ar5416Addac_9160_1_1` shows revision-specific fragility.
- Study notes: treat this file as firmware-like data, not algorithmic code. The main thing to learn is which tables correspond to which silicon revision and which mode index each column serves.
