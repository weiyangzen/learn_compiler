# Research: sources/bpf-next/lib/test_maple_tree.c

Source group: `group-003984-1a345d8979cb`
Grouped report: `Docs/researches/groups/group-003984-1a345d8979cb_research.md`

## `sources/bpf-next/lib/test_maple_tree.c`
Purpose: large self-test module for `linux/maple_tree.h`, exercising basic CRUD, range operations, gap search/allocation, iterator state machines, duplication/forking, and many historical regression cases.

Important symbols/configuration: `MT_BUG_ON` is redefined to count pass/run totals when `CONFIG_DEBUG_MAPLE_TREE` is off; `MAPLE_32BIT` gates expectations by node slot count; many helpers wrap `mtree_*` and `mas_*` APIs (`check_seq`, `check_ranges`, `check_find`, `check_state_handling`, `alloc_cyclic_testing`); optional `BENCH_*` macros switch from correctness tests to microbenchmarks.

Dependencies/integration: depends on Maple Tree core, XArray value encoding (`xa_mk_value`, `XA_ZERO_ENTRY`), RCU, rwsems, and module init/exit; `maple_tree_seed()` is the orchestration entrypoint and returns `-EINVAL` if any counted assertion fails.

Risks: this file encodes deep implementation expectations such as iterator status transitions (`ma_none`, `ma_overflow`, `ma_underflow`), node height changes, and hole-search semantics; many tests are architecture/config-sensitive (`CONFIG_64BIT`, `MAPLE_32BIT`), so failures can reflect ABI/config drift rather than simple logic bugs.

Study notes: treat it as an executable spec for Maple Tree semantics. The most valuable clusters are range overwrite/rebalance tests, `mas_*` state-transition tests, allocation-hole search (`mtree_alloc_range`, `mas_empty_area*`), and the long `check_fuzzer()` regression corpus documenting previously fixed corner cases.
