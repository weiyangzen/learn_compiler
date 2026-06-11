# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_map_elem.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_map_elem.c`
Very small `iter/bpf_map_elem` program that kernel-reads a `__u32` from `ctx->value` and accumulates `value_sum`. Its role is verifying safe probe-read usage against iterator values.
