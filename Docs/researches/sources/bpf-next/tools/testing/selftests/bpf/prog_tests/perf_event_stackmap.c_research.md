# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/perf_event_stackmap.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/perf_event_stackmap.c`
- Purpose: validates stack-trace and branch-stack capture from a perf-event BPF program by generating a predictable user call chain.
- Key symbols/config: `func_1`..`func_6` are `noinline` to preserve frames; `test_perf_event_stackmap()` configures a hardware cycles event with `PERF_SAMPLE_IP | PERF_SAMPLE_BRANCH_STACK | PERF_SAMPLE_CALLCHAIN` and `PERF_SAMPLE_BRANCH_CALL_STACK`.
- Dependencies/integration: `perf_event_stackmap.skel.h`, perf attach via `bpf_program__attach_perf_event()`, CPU affinity to CPU 0, and skeleton `data` fields `stackid_*`/`stack_*`.
- Risks/study notes: skips if the PMU event is unsupported; the assertions are sentinel-style (`== 2`) and rely on BPF-side conventions not shown here.
