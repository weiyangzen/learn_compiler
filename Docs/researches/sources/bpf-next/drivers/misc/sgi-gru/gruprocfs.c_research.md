# Research: sources/bpf-next/drivers/misc/sgi-gru/gruprocfs.c

Source group: `group-002310-8fc78738bdc5`
Grouped report: `Docs/researches/groups/group-002310-8fc78738bdc5_research.md`

## `sources/bpf-next/drivers/misc/sgi-gru/gruprocfs.c`
- Purpose: `/proc/sgi_uv/gru` observability and debug knobs for statistics, MCS op timing, debug options, and live GRU/CCH status.
- Important symbols/config: `statistics_show()`, `mcs_statistics_show()`, `options_show()/write()`, sequence iterators for `cch_status` and `gru_status`, `gru_proc_init()/exit()`.
- Dependencies: consumes global counters `gru_stats`, `mcs_op_statistics`, `gru_options`, `gru_max_gids`, and live `gru_state`/`gru_thread_state` structures from `grutables.h`.
- Integration role: primary runtime inspection path for driver behavior and resource occupancy.
- Risks: statistics reset is blunt `memset()` on atomic-containing structs; status output reads live state without extra locking, so it is best-effort diagnostic output rather than strongly consistent state.
- Study notes: `debug_options` is a bitmask front-end for `OPT_DPRINT` and `OPT_STATS`, so proc writes directly alter logging/statistics overhead.
