# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/xdp_metadata.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/xdp_metadata.c`
- Purpose: AF_XDP metadata export example plus simple devmap redirect helper.
- Key symbols: `xsk`, `prog_arr`, `dev_map`; ksym metadata helpers; `rx()` reserves `struct xdp_meta`, fetches timestamp/hash/VLAN, and redirects UDP dport 8080 packets.
- Dependencies/integration: uses `bpf_xdp_adjust_meta` and `bpf_redirect_map`; expects `xdp_metadata.h` layout shared with userspace.
- Risks/study notes: special-cases veth timestamp returning zero by forcing `rx_timestamp = 1`; `prog_arr` is declared but unused in the visible file.
