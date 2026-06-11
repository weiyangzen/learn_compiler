# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_devmap_helpers.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_devmap_helpers.c`
- Purpose/integration: verifies that XDP programs attached with expected type `BPF_XDP_DEVMAP` can access `egress_ifindex`.
- Key symbols/deps/risks: `xdpdm_devlog()` computes packet length and logs ingress/egress device IDs with `bpf_trace_printk()`. The file comment is the key study note: without the correct expected attach type, loader verification should fail.
