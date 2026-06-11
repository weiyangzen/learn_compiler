# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/get_stackid_cannot_attach.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/get_stackid_cannot_attach.c`
Purpose: enforces attach-time constraints for stack-ID collection on perf events based on perf sample configuration. Important symbols are the crafted `perf_event_attr`, override of `skel->progs.oncpu` to `BPF_PROG_TYPE_PERF_EVENT`, and the three attach cases: no callchain, with callchain, and `exclude_callchain_kernel`. Dependencies: `test_stacktrace_build_id.skel.h`, perf events, and `bpf_program__attach_perf_event()`. Risks/study notes: mostly an errno/attach-permission test gated by PMU support.
