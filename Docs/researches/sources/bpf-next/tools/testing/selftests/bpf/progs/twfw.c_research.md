# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/twfw.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/twfw.c`
Purpose: verifier regression around bounded indexing into a one-word mask array using a rule sequence number. Important symbols: `TWFW_MAX_TIERS`, maps `rules` and `tiers`, and `twfw_verifier()` in `cgroup_skb/ingress`. Dependencies/integration: array-map lookups feed a conditional `tier->mask[rule->seqnum / 64]` guarded by `rule->seqnum < TWFW_MAX_TIERS`. Risks/study: key issue is proving `rule->seqnum / 64` is always `0`; macro value and comment show the intended verifier boundary.
