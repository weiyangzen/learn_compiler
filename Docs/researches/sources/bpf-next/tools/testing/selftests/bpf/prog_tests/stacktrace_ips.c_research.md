# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/stacktrace_ips.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/stacktrace_ips.c`
- Purpose: validates exact collected stack IPs for multiple attachment mechanisms on x86_64 only: kprobe multi, raw tracepoint, classic kprobe, and fentry/fexit.
- Important symbols: `check_stacktrace_ips()` resolves recorded IPs to kallsyms and compares expected symbol addresses; each attachment-specific helper triggers `bpf_testmod_stacktrace_test` and checks expected call chains.
- Dependencies: `stacktrace_ips.skel.h`, kallsyms helpers, `trigger_module_test_read()`, `CONFIG_UNWINDER_ORC`, and `bpf_testmod`.
- Integration role: precise stack-walking correctness test across tracing frontends, using the same BPF map output but different attachment styles.
- Risks/study notes: gated to `__x86_64__`; depends on ORC unwinder and module symbols; raw tracepoint case also queries the JITed BPF program symbol address via `bpf_prog_get_info_by_fd`.
