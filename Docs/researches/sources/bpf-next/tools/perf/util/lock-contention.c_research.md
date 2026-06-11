# Research: sources/bpf-next/tools/perf/util/lock-contention.c

Source group: `group-004556-6008f527a1d8`
Grouped report: `Docs/researches/groups/group-004556-6008f527a1d8_research.md`

## `sources/bpf-next/tools/perf/util/lock-contention.c`
- Purpose: utility support for lock contention analysis, mainly callstack filtering and lock-stat hash lookup/allocation.
- Important symbols/config:
  - Global `callstack_filters` list stores substrings parsed by `parse_call_stack()`.
  - `lockhash_table` is a global hash table indexed by `LOCKHASH_BITS`.
  - `lock_stat_find()` and `lock_stat_findnew()` locate or create `struct lock_stat` records keyed by lock address.
  - `match_callstack_filter()` resolves kernel symbols per callchain IP and matches any configured substring.
- Dependencies: `machine__find_kernel_symbol()`, perf env arch detection, Linux list/hlist/hash helpers.
- Integration role: feeds higher-level lock contention reporting with filtering and per-lock aggregation state.
- Risks:
  - `parse_call_stack()` accepts comma or space separated tokens and stores raw substrings, so matching is broad.
  - `match_callstack_filter()` only resolves kernel symbols; unresolved frames are skipped silently.
  - PowerPC-specific zero-frame handling is hard-coded and architecture-sensitive.
- Study notes: the filter model is “substring anywhere in kernel symbol name,” not exact symbol identity.
