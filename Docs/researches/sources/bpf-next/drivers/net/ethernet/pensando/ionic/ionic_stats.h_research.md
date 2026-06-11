# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_stats.h

Source group: `group-002612-ae69d9cceeb1`
Grouped report: `Docs/researches/groups/group-002612-ae69d9cceeb1_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_stats.h`
- Purpose: shared stats metadata definitions: descriptor macros, group callback interface, and offset-based counter readers.
- Important symbols: `IONIC_*_STAT_DESC` macros, `struct ionic_stats_group_intf`, `IONIC_READ_STAT64`, `IONIC_READ_STAT_LE64`, and `struct ionic_stat_desc`.
- Dependencies: `offsetof`, `ETH_GSTRING_LEN`, endian conversion helpers, and the various stats struct types named in the macros.
- Integration role: provides the generic mechanism used by `ionic_stats.c` to describe counters without hardcoding per-field access logic in every reporting path.
- Risks: offset-based casts have no type safety; if a descriptor points at the wrong field type or a struct layout changes, reads silently become wrong.
- Study notes: this is a lightweight reflection layer for C structs; the interface is intentionally minimal: count, strings, values.
