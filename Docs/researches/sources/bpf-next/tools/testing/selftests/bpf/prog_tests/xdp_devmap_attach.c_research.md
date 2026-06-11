# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_devmap_attach.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_devmap_attach.c`
- Purpose: parallel to CPUMAP tests, but for DEVMAP entry programs and devmap-specific verifier constraints.
- Important symbols/config: `test_xdp_with_devmap_helpers()` inserts a `BPF_XDP_DEVMAP` program into a devmap entry, verifies `prog_id`, triggers live redirect, and rejects wrong program types/frags mixing; `test_neg_xdp_devmap_helpers()` expects load failure when egress ifindex is accessed without attach type; `test_xdp_devmap_tailcall()` checks attach-type combinations for tailcalls.
- Dependencies/integration: uses three skeletons: normal helpers, tailcall verifier cases, and frags helpers; `test_xdp_with_devmap_helpers_veth()` exercises the same path on a real veth pair instead of loopback.
- Risks/study notes: this file captures both runtime map-entry semantics and verifier-time attach-type discipline; frags compatibility is again explicitly enforced in both directions.
