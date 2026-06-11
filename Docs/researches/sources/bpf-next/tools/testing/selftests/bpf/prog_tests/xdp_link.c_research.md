# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_link.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_link.c`
- Purpose: covers interaction between legacy XDP attachment and BPF link-based XDP attachment/update/detach semantics.
- Important symbols/config: loads two identical skeletons to get distinct program IDs, first attaches via `bpf_xdp_attach()`, then verifies link attach is blocked; after detach, attaches via `bpf_program__attach_xdp()`, validates replacement blocking, uses `bpf_link__update_program()`, and inspects `bpf_link_info`.
- Dependencies/integration: depends on `test_xdp_link.skel.h` and standard prog/link info APIs.
- Risks/study notes: key study point is exclusivity between legacy attach and links, and that detached link info retains `prog_id` but zeroes the bound ifindex.
