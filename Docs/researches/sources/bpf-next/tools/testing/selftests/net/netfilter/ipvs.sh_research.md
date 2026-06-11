# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/ipvs.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/ipvs.sh`
Purpose: end-to-end IPVS validation for direct routing, NAT, and tunnel modes using a three-namespace topology and actual TCP data transfer comparison. Important functions are `setup`, `server_listen`, `client_connect`, `verify_data`, and per-mode `test_dr`, `test_nat`, `test_tun`. Dependencies: `ipvsadm`, `socat`, IPVS modules, `ipip` for tunnel mode. Risks/study notes: mostly data-plane oriented; no fine-grained inspection of IPVS state/counters, and cleanup/re-setup happens between each mode.
