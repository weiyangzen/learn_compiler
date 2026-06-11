# Research: sources/bpf-next/tools/testing/radix-tree/main.c

Source group: `group-004572-1041eb3f8ad3`
Grouped report: `Docs/researches/groups/group-004572-1041eb3f8ad3_research.md`

## `sources/bpf-next/tools/testing/radix-tree/main.c`
- Purpose: primary userspace test runner for radix-tree/xarray coverage, combining regression tests, iteration stress, IDR/IDA suites, tag-copy checks, gang lookups, dynamic height checks, and benchmarks.
- Important symbols: helper suites like `gang_check()`, `dynamic_height_check()`, `copy_tag_check()`, `single_thread_tests()`, and `main()` option parsing (`-l`, `-s`, `-v`).
- Dependencies: `test.h`, `regression.h`, radix-tree/xarray helpers, benchmark module, RCU registration.
- Integration role: orchestrates nearly the full radix-tree test surface in one executable and prints seed/verbosity info for reproducibility.
- Risks: broad, long-running stateful harness; some loops expand heavily with `-l`; uses random seeds and timing, so reproducing failures depends on seed capture.
- Study notes: `copy_tag_check()` is a good semantic test for tag propagation correctness, while `single_thread_tests()` shows intended execution order and cleanup barriers between suites.
