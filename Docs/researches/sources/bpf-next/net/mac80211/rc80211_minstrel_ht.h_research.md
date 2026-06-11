# Research: sources/bpf-next/net/mac80211/rc80211_minstrel_ht.h

Source group: `group-004093-6bba90a23d0b`
Grouped report: `Docs/researches/groups/group-004093-6bba90a23d0b_research.md`

## `sources/bpf-next/net/mac80211/rc80211_minstrel_ht.h`
- Purpose: shared definitions for the minstrel HT implementation and its debugfs companion.
- Important symbols/configuration:
  - Encodes group/rate identifiers with `MI_RATE()`, `MI_RATE_GROUP()`, `MI_RATE_IDX()`.
  - Defines algorithm sizing constants: `MAX_THR_RATES`, `MINSTREL_GROUPS_NB`, `MCS_GROUP_RATES`, `MINSTREL_SAMPLE_RATES`, `MINSTREL_SAMPLE_INTERVAL`.
  - Fixed-point helpers: `MINSTREL_FRAC`, `MINSTREL_TRUNC`, EWMA constants, and moving-average filter coefficients.
  - Main state structs: `minstrel_priv`, `mcs_group`, `minstrel_rate_stats`, `minstrel_mcs_group_data`, `minstrel_sample_category`, `minstrel_ht_sta`.
- Dependencies/configuration:
  - Uses `linux/bitfield.h` for compact group/index encoding.
  - `CONFIG_MAC80211_DEBUGFS` adds `fixed_rate_idx` into `minstrel_priv`.
- Integration role: ABI-like internal contract between the core minstrel implementation and debugfs rendering code; any layout change affects both files.
- Risks:
  - Group numbering/order is semantically significant and must match the table construction macros in `rc80211_minstrel_ht.c`.
  - `supported[]` and `rates[]` sizes are compile-time derived; changing `MINSTREL_MAX_STREAMS` or group counts has broad ripple effects.
- Study notes:
  - This header is the key to decoding minstrel’s compressed rate identifiers and per-group data layout.
  - The fixed-point macros explain most of the probability/throughput arithmetic in the `.c` file.
