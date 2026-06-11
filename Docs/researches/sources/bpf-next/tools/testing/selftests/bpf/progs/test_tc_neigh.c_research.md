# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_neigh.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_neigh.c`
- Purpose/integration: TC neighbor-redirection test that zeroes MAC addresses and uses `bpf_redirect_neigh()` toward source/destination interfaces based on remote endpoint matching.
- Key symbols/deps/risks: helpers `is_remote_ep_v4/v6`, constants for source/destination IPs, interface globals `IFINDEX_SRC/DST`, and validators `tc_chk`, `tc_dst`, `tc_src`. Relies on direct packet parsing and manual L2 rewrite to force neighbor resolution.
