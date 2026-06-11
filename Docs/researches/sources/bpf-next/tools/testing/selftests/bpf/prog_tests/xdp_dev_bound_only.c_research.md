# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_dev_bound_only.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_dev_bound_only.c`
- Purpose: regression test for device-bound-only XDP program loading versus offload-device handling.
- Important symbols/config: `load_dummy_prog()` builds a 2-insn XDP program and passes `prog_ifindex` plus optional `BPF_F_XDP_DEV_BOUND_ONLY`; the test loads one dev-bound-only program on a veth, then expects a plain device-bound load without the flag to fail with `-EINVAL`.
- Dependencies/integration: only uses raw libbpf program load APIs and a temporary netns/veth.
- Risks/study notes: the whole point is preventing a kernel NULL dereference in offload bookkeeping when a non-offload device receives a program with `prog_ifindex`.
