# Research: sources/bpf-next/drivers/net/fjes/fjes_ethtool.c

Source group: `group-002680-96c9e09a49b1`
Grouped report: `Docs/researches/groups/group-002680-96c9e09a49b1_research.md`

## `sources/bpf-next/drivers/net/fjes/fjes_ethtool.c`
- Purpose: Ethtool ops for stats, register dump, static link settings, and debug trace dump control.
- Important symbols/config: `struct fjes_stats`, `fjes_gstrings_stats`, `FJES_STATS_LEN`, `fjes_get_ethtool_stats`, `fjes_get_strings`, `fjes_get_regs`, `fjes_set_dump`, `fjes_get_dump_flag`, `fjes_get_dump_data`, `fjes_ethtool_ops`.
- Dependencies: Reads `struct fjes_adapter` and `struct fjes_hw`, register offsets via `rd32()`, and debug mode entry points `fjes_hw_start_debug/stop_debug`.
- Integration role: Surfaces driver metrics and a firmware/hardware trace buffer to standard ethtool tooling.
- Risks:
  - `FJES_STAT("tx_bytes", stats64.rx_bytes)` is almost certainly a bug: the stat label says `tx_bytes` but the offset points to `rx_bytes`.
  - `FJES_STATS_LEN` depends on `netdev` in a macro expansion; it works in `get_sset_count()` but is non-obvious and brittle.
  - Register dump layout is sparse/fixed-width; consumers need to know the index map.
- Study notes: The endpoint stats appended after the generic stats are the best observable map of the share/unshare/interrupt protocol.
