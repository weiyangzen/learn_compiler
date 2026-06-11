# Research: sources/bpf-next/net/mac80211/rc80211_minstrel_ht_debugfs.c

Source group: `group-004093-6bba90a23d0b`
Grouped report: `Docs/researches/groups/group-004093-6bba90a23d0b_research.md`

## `sources/bpf-next/net/mac80211/rc80211_minstrel_ht_debugfs.c`
- Purpose: exports per-STA minstrel HT statistics through debugfs in human-readable and CSV forms.
- Important symbols:
  - `minstrel_ht_add_sta_debugfs()` creates `rc_stats` and `rc_stats_csv`.
  - `minstrel_ht_stats_open()` and `minstrel_ht_stats_csv_open()` allocate a 32 KiB buffer, render current stats once, and expose them via simple read handlers.
  - `minstrel_ht_stats_dump()` / `_csv_dump()` iterate all supported groups/rates and print selection markers, airtime, expected throughput, probability, retry counts, and cumulative counters.
  - `minstrel_ht_is_sample_rate()` annotates currently queued sample rates with `S`.
- Dependencies/configuration:
  - Depends on `minstrel_mcs_groups`, `minstrel_*_bitrates`, and `minstrel_ht_get_tp_avg()` from the main minstrel implementation.
  - Entire file is debug/instrumentation-oriented; meaningful only with debugfs enabled.
- Integration role: observability layer for the minstrel HT algorithm, useful for tuning and debugging without affecting TX decisions.
- Risks:
  - Fixed 32 KiB render buffer is guarded only by `WARN_ON`; more groups/output fields could overflow expectations.
  - Output is a point-in-time snapshot built at open time, so rapidly changing counters may already be stale by read.
- Study notes:
  - Good companion when studying minstrel selection logic: markers `A/B/C/D/P/S` map directly to max throughput, max probability, and sample choices.
  - CSV output repeats total/sample packet and A-MPDU average fields on every line for easier post-processing.
