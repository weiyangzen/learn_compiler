# Research: sources/binutils-gdb/sim/common/sim-arange.c

Source group: `group-000600-fbec077559ec`
Grouped report: `Docs/researches/groups/group-000600-fbec077559ec_research.md`

## `sources/binutils-gdb/sim/common/sim-arange.c`
- Purpose: mutable address-range set implementation using a sorted linked list for updates and a balanced search tree for fast membership tests.
- Important symbols: `frob_range` performs add/delete normalization; `build_search_tree` rebuilds `ADDR_RANGE_TREE`; public entry points are `sim_addr_range_add`, `sim_addr_range_delete`, and `sim_addr_range_hit_p`.
- Dependencies/integration: uses `ADDR_RANGE`/`ADDR_SUBRANGE` from `sim-arange.h`, `address_word` from simulator basics, and libiberty allocation helpers (`ZALLOC`, `xmalloc`); this is inline-includable module code.
- Risks: every add/delete frees and rebuilds the whole tree, so updates are O(n) to O(n log n); boundary math like `start - 1` / `end + 1` can be delicate at address extremes; recursive tree free/build assumes reasonable range counts.
- Study notes: semantics merge adjacent ranges on insertion, split ranges on deletion, and keep the list canonical before tree rebuilding.
