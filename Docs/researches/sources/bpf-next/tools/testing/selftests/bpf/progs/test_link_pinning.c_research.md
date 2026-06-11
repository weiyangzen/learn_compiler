# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_link_pinning.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_link_pinning.c`
Minimal pair of programs used to test BPF link pinning for raw tracepoint and BTF tracepoint attachments. `in` and `out` globals are the only state: each program copies `in` to `out`. Integration-wise the file is about link lifecycle/pinning, not helper semantics.
