# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/trigger_bench.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/trigger_bench.c`
Purpose: benchmark trigger matrix for many attach types. Important symbols: cacheline-aligned `hits[MAX_CPUS]`, `stack_heap` percpu array, `inc_counter()`, `do_stacktrace()`, and a large set of probe programs (`uprobe`, `raw_tp`, `kprobe`, `fentry`, `fmod_ret`, `tp`, `usdt`). Dependencies/integration: uses optional `?` sections so one object can back multiple benchmark modes; optionally exercises `bpf_get_stack()` and a weak kfunc `bpf_modify_return_test_tp`. Risks/study: behavior is intentionally synthetic; `CPU_MASK`/`MAX_CPUS` must match benchmark harness expectations.
