# Research: sources/bpf-next/tools/testing/selftests/bpf/cap_helpers.h

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/cap_helpers.h`
- Purpose: capability helper declarations plus fallback definitions for `CAP_PERFMON` and `CAP_BPF`.
- Important symbols: `CAP_PERFMON`, `CAP_BPF`, and the two helper declarations.
- Dependencies/integration: paired with `cap_helpers.c`.
- Risks/study notes: small compatibility header for older kernel/libc environments.
