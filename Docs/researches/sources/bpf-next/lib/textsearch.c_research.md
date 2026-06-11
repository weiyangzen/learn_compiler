# Research: sources/bpf-next/lib/textsearch.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/textsearch.c`
Purpose: core registry/lifecycle layer for pluggable text-search algorithms. It manages algorithm registration, lookup, module pinning, configuration preparation/destruction, and a convenience path for linear buffers.

Important symbols/config: global `ts_ops` list protected by `ts_mod_lock` and traversed under RCU; `textsearch_register()`, `textsearch_unregister()`, `textsearch_prepare()`, `textsearch_destroy()`, and `textsearch_find_continuous()`. `TS_AUTOLOAD` optionally triggers `request_module("ts_%s", algo)`.

Dependencies/integration: this is the integration point for algorithms like `bm`, `fsm`, and `kmp` via `struct ts_ops`. `textsearch_find_continuous()` installs `get_linear_data()` into `conf->get_next_block`, bridging linear callers into the generic block-driven search API.

Risks/study notes: module refcount handling is central; lookup acquires `owner`, destroy releases it. `textsearch_unregister()` uses `list_del_rcu()` but does not call `synchronize_rcu()`, so correct teardown depends on surrounding module/lifetime rules outside this file.
