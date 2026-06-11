# Research: sources/bpf-next/tools/testing/radix-tree/regression4.c

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/radix-tree/regression4.c`
Purpose: stress test for a read-mostly lookup invariant while another thread repeatedly inserts/deletes an unrelated entry. Important symbols are `reader_fn()`, `writer_fn()`, `mt_tree`, and `regression4_test()`, using RCU read-side lookups plus a pthread barrier. Integration role: ensures churn at index 1 never makes repeated `radix_tree_lookup(&mt_tree, 0)` return anything except `&obj0`; risk is that it is probabilistic and only observes one failure mode. Study note: this is a compact concurrency regression with no custom data structure beyond sentinel integers.
