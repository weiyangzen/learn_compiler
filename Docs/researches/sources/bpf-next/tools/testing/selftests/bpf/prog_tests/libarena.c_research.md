# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/libarena.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/libarena.c`
Purpose: runs the libarena BPF test suite after reserving arena pages and resetting buddy state between most tests. Important symbols are `run_libarena_test()`, `libarena_run_prog[_args]()`, `arena_alloc_reserve_args`, and `libarena_is_test_prog(name)`. Dependencies: userspace `libarena/*` headers/helpers and `libarena/libarena.skel.h`. Risks/study notes: this is harness glue around a larger arena test corpus; reset skipping for `test_buddy*` is intentional.
