# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_build_id.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_build_id.c`
User-stack build-ID collection test comparing non-sleepable and sleepable uprobe.multi hooks. Each program fills a `bpf_stack_build_id[128]` buffer with `bpf_get_stack(..., BPF_F_USER_STACK | BPF_F_USER_BUILD_ID)` and records the helper return code.
