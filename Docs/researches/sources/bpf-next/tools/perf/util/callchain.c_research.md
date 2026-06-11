# Research: sources/bpf-next/tools/perf/util/callchain.c

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/callchain.c`
- Purpose: implements perf callchain parsing, storage, sorting, merging, formatting, and TLS cursor lifecycle. The core data structure is a prefix tree of `struct callchain_node` children in `rb_root_in`, later re-sorted into output rbtrees according to display mode.
- Important symbols/config: global `callchain_param` / `callchain_param_default`; option parsers `parse_callchain_record[_opt]`, `parse_callchain_report_opt`, `perf_callchain_config`; mode registration via `callchain_register_param`; record modes `CALLCHAIN_FP/DWARF/LBR`; `dwarf_callchain_users` side flag.
- Dependencies: tightly coupled to symbol/thread/map resolution (`thread__resolve_callchain`, `map_symbol__copy`, `map__dso`, `dso__short_name`), branch accounting (`branch_type_count`), hist entries, perf sample metadata, and Linux rb/list helpers. Uses `pthread_key_t` for per-thread cursors.
- Integration role: bridges raw sample callchains into `hist_entry->callchain`, supports report/top config parsing, formats display values, and exposes helpers for total hits, branch stats, average cycles, deferred callchain merge, and generic per-node iteration.
- Risks: many global mutable settings mean parsing order matters; comparison semantics depend on global `callchain_param.key`; branch statistic handling is subtle and split across “from” vs “to” frames; tree split/merge code is allocation-heavy and error paths are easy to get wrong; several helpers assume caller already committed/reset the cursor correctly.
- Study notes: focus on `append_chain`/`split_add_child` for tree construction, `sort_chain_*` for report ordering, and `match_chain_*` for aggregation identity. `match_chain_dso_addresses` intentionally compares DSO-relative addresses, not absolute IPs.
