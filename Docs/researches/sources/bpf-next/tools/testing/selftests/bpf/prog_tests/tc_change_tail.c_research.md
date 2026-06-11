# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_change_tail.c

Source group: `group-004587-11f473f662c2`
Grouped report: `Docs/researches/groups/group-004587-11f473f662c2_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_change_tail.c`
- Purpose: validates a TCX-attached program that changes packet tailroom/length and reports return codes through BSS data.
- Important symbols: `bpf_program__attach_tcx()`, `create_pair()`, `xsend()`, `skel->data->change_tail_ret`; payloads `"Tr"`, `"G"`, `"E"`, `"Z"` drive different expected outcomes.
- Dependencies: `test_tc_change_tail.skel.h`, `socket_helpers.h`, loopback attach via `LO_IFINDEX`.
- Integration role: small end-to-end socket-path regression test proving TCX program execution and that skb tail adjustment success/failure propagates into observable recv lengths and BPF-side status.
- Risks: relies on exact single-byte/two-byte recv behavior and BPF program semantics not shown here; failures can be timing- or kernel-helper-sensitive.
- Study notes: the interesting logic is in the BPF object behind `change_tail`; this C file mostly checks user-visible effects and errno mirroring.
