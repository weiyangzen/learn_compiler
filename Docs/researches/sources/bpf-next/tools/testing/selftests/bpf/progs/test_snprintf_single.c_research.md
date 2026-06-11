# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_snprintf_single.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_snprintf_single.c`
Negative load-time formatting test where the format string `fmt` is filled from user space, so `bpf_snprintf()` should not accept it as a constant. The program itself simply calls `bpf_snprintf(NULL, 0, fmt, &arg, sizeof(arg))`. It exists to ensure format strings must be verifier-known constants.
