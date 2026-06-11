# Research: sources/bpf-next/include/linux/textsearch.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/textsearch.h`
- Purpose: generic pluggable text-search framework.
- Important symbols: flags `TS_AUTOLOAD`, `TS_IGNORECASE`; state/config/ops structs `ts_state`, `ts_ops`, `ts_config`; inline search helpers `textsearch_find()`, `textsearch_next()`, pattern accessors; allocator `alloc_ts_config()`, private-area accessor `ts_config_priv()`.
- Dependencies: kernel lists, module ownership, slab allocation, error pointers.
- Integration role: search algorithms register via `textsearch_register()`, and users prepare a config by algorithm name and search via callbacks that feed block-oriented data.
- Risks/study notes: block-search API depends on correct `get_next_block()`/`finish()` behavior and state persistence in `state->cb`; `textsearch_next()` always calls `finish()` after each `find`, so algorithm/users must expect that lifecycle.
