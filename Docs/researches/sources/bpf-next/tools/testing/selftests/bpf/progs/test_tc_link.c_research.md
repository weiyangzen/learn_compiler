# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_link.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_link.c`
- Purpose/integration: TC link/chain behavior test covering multiple ingress/egress programs, packet type mutation, and core reads from `sk_buff->dev`.
- Key symbols/deps/risks: booleans `seen_tc1..seen_tc8`, packet-type globals, `set_type`, and `tc8()` reading `needed_headroom/tailroom`. `tc1`/`tc7` toggle between host and multicast by editing Ethernet destination and `pkt_type`; the rest mostly record execution order and return `TCX_NEXT` or `TCX_PASS`.
