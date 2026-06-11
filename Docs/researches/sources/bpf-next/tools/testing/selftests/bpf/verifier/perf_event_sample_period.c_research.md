# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/perf_event_sample_period.c

Source group: `group-004606-337fe5ce5f47`
Grouped report: `Docs/researches/groups/group-004606-337fe5ce5f47_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/perf_event_sample_period.c`
Purpose: confirms that `struct bpf_perf_event_data.sample_period` is accessible at byte/half/word/dword widths in `BPF_PROG_TYPE_PERF_EVENT`. Important configuration is the `offsetof(...)` use guarded by compile-time endianness and fixed accepted result. Integration role: ABI regression coverage for context field access rules. Risks/study notes: endianness branches matter because subword loads target the correct bytes of a 64-bit field.
