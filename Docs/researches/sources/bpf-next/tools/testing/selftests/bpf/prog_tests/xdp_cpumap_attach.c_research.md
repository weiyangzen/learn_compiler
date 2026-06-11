# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_cpumap_attach.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_cpumap_attach.c`
- Purpose: tests CPUMAP entry programs: attaching allowed program types, rejecting invalid FDs/program types, and enforcing frags/non-frags compatibility.
- Important symbols/config: `test_xdp_with_cpumap_helpers()` attaches a redirecting XDP program to loopback in SKB mode, inserts a `BPF_XDP_CPUMAP` program into `cpu_map`, verifies stored `prog_id`, triggers redirect, and exercises negative updates; `test_xdp_with_cpumap_frags_helpers()` mirrors the positive path for frags programs.
- Dependencies/integration: depends on `test_xdp_with_cpumap_helpers.skel.h` and `...frags_helpers.skel.h`, plus namespace setup to bring loopback up.
- Risks/study notes: checks are specifically about map-entry ABI and kernel validation, not packet contents; the mixed frags/non-frags rejection is an important compatibility rule surfaced directly here.
