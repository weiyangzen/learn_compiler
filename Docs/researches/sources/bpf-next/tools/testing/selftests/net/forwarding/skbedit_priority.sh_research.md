# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/skbedit_priority.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/skbedit_priority.sh`
Purpose: verifies `action skbedit priority` influences band selection on a downstream PRIO qdisc.

Important symbols/configuration: bridge between `$swp1` and `$swp2`; `$swp2` root qdisc is `prio bands 8 priomap 7 6 5 4 3 2 1 0`. `test_skbedit_priority_one()` installs a flower rule either on `$swp1 ingress` or `$swp2 egress`, sends 10 UDP packets, then checks the expected PRIO class counter `10:$((8 - prio))`.

Dependencies: `lib.sh`, tc qdisc/filter stats helpers, `mausezahn`.

Integration role: covers metadata rewrite on both ingress and egress paths and its effect on later qdisc classification.

Risks/study notes: mapping is intentionally inverted by the `priomap`; verifying both filter hit count and class packet count prevents false passes from unrelated traffic.
