# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_pinning_invalid.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_pinning_invalid.c`
Invalid pinning metadata test: `__uint(pinning, 2)` is intentionally unsupported. No runtime program logic matters; map creation should fail. It is a loader-side validation case.
