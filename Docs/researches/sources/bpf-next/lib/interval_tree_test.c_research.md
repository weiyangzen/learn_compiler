# Research: sources/bpf-next/lib/interval_tree_test.c

Source group: `group-003974-3b4f15e3995f`
Grouped report: `Docs/researches/groups/group-003974-3b4f15e3995f_research.md`

## `sources/bpf-next/lib/interval_tree_test.c`
- Purpose: loadable self-test and microbenchmark module for interval-tree behavior and performance.
- Important symbols: module parameters `nnodes`, `perf_loops`, `nsearches`, `search_loops`, `search_all`, `max_endpoint`, `seed`; test routines `basic_check()`, `search_check()`, `intersection_range_check()`, and optional `span_iteration_check()`.
- Dependencies: interval-tree API, PRNG state, bitmaps, cycle counter (`get_cycles()`), and maple tree comparison logic when `CONFIG_INTERVAL_TREE_SPAN_ITER` is enabled.
- Integration role: validation harness, not production logic; it stress-tests insertion/removal, point/range iteration correctness, and span iteration against an independent maple-tree model.
- Risks: this is benchmark-style test code, so timings are environment-sensitive; assertions are mostly `WARN_ON_ONCE`; module init deliberately returns `-EAGAIN` to unload immediately after running.
- Study notes: `init()` randomizes inclusive `[start,last]` intervals with `a <= b`; correctness checks compare iterator output against brute-force bitmap marking; span iteration uses `mtree_store_range()` plus maple-tree walking as the oracle.
