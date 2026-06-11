# Research: sources/bpf-next/tools/testing/selftests/sched_ext/peek_dsq.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/peek_dsq.c`
Purpose: userspace driver that attaches the peek scheduler, starts background workload threads, waits for enqueue activity, then inspects BPF globals and map contents. Key symbols: `workload_thread_fn()`, `print_observed_pids()`, timeout loop waiting for `enqueue_count`, and multiple textual checks comparing expected pointer/PID observations. Dependencies/integration: pthreads plus direct BPF map reads from `peek_results`. Risks/study notes: includes Unicode check/cross characters in output; pass criteria differ between native/compat mode using `debug_ksym_exists`, so interpretation depends on kernel feature availability.
