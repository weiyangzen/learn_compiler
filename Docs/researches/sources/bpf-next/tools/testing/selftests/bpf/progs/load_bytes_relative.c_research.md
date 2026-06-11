# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/load_bytes_relative.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/load_bytes_relative.c`
Purpose: helper behavior test for `bpf_skb_load_bytes_relative()` in `cgroup_skb/egress`. It expects MAC-header access to fault, NET-header access to succeed, and an oversized NET offset to fault, storing pass/fail into `test_result`. Risk focus is hook-specific header origin semantics.
