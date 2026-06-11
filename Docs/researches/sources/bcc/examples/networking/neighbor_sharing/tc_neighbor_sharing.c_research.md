# Research: sources/bcc/examples/networking/neighbor_sharing/tc_neighbor_sharing.c

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/neighbor_sharing/tc_neighbor_sharing.c`
- Purpose: tc-based demo of sharing learned client IP state between interfaces to classify “known neighbor” traffic.
- Key symbols/config: `learned_ips` hash keyed by destination/source IPv4; `classify_neighbor()` learns source IPs, `classify_wan()` checks whether destination IP exists and returns stored class value, `pass()` is a trivial allow function.
- Integration/risk/study notes: very small policy model; only IPv4 is handled and any non-IP or unknown-IP traffic falls through to class `0`.
