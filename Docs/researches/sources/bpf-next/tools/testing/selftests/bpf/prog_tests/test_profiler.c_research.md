# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_profiler.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_profiler.c`
- Purpose: smoke-tests three profiler program variants by loading, attaching, and invoking a raw-tracepoint program via test-run context.
- Key symbols: `sanity_run()` passes a synthetic `__u64 args[] = {1,2,3}` context and expects nonzero `retval`; skeletons are `profiler1`, `profiler2`, `profiler3`.
- Execution path: each skeleton is opened/loaded, attached, and its `raw_tracepoint__sched_process_exec` program is run with `bpf_prog_test_run_opts()`.
- Dependencies/integration: includes shared BPF-side declarations from `progs/profiler.h` and depends on raw tracepoint program test-run support.
- Risks/study notes: very narrow validation; it confirms load/attach/test-run viability, not profiling correctness across live events.
