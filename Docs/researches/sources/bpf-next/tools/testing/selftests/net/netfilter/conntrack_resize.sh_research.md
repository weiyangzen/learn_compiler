# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_resize.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_resize.sh`
Purpose: broad conntrack stress suite covering table resizing, dumps, flushes, sysctl immutability, per-netns limits, timeout changes, and flood traffic. Important helpers are `insert_ctnetlink`, `ctresize`, `ctflush`, `ct_pingflood`, `ct_udpflood`, `ct_udpclash`, `check_dump`, and `test_*` orchestrators. Dependencies: `conntrack`, `nft`, optional `socat`, optional `udpclash`, global sysctls, root. Risks/study notes: highly timing-sensitive and stateful, mutates host-level conntrack sysctls, uses randomization heavily, and treats taint/crash avoidance as a major outcome.
