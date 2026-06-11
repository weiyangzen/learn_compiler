# Research: sources/bpf-next/lib/test_vmalloc.c

Source group: `group-003984-1a345d8979cb`
Grouped report: `Docs/researches/groups/group-003984-1a345d8979cb_research.md`

## `sources/bpf-next/lib/test_vmalloc.c`
Purpose: stress/performance test suite for vmalloc-family allocators and related APIs, runnable concurrently across worker threads with configurable masks, repeats, and loop counts.

Important symbols/configuration: many module params control workload (`nr_threads`, `test_repeat_count`, `test_loop_count`, `nr_pages`, `use_huge`, `run_test_mask`, etc.). `test_case_array[]` enumerates cases such as fixed/random vmalloc sizes, alignment tests, per-cpu allocation, `kvfree_rcu`, `vm_map_ram`, and non-blocking `__vmalloc`; `xfail` marks cases expected to fail. `do_concurrent_test()` coordinates kthread workers via SRCU and completions.

Dependencies/integration: uses vmalloc, per-cpu allocators, bulk page allocation, SRCU, kthreads, and random APIs. The module returns `-EAGAIN` when built as a module so it unloads after execution.

Risks: this is a heavy stress harness with many allocation loops and concurrency; runtime and memory pressure are intentionally high. Some cases are expected failures (`align_shift_alloc_test`, `no_block_alloc_test`) and are counted separately.

Study notes: the test-mask plus `test_case_array[]` is the roadmap. `test_func()` shows the reporting model: per-case pass/fail/xfail counts and average time per repeat.
