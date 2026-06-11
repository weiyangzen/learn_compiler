# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre.sh`
Purpose: base mirror-to-GRE regression test for `tc action mirred egress mirror` toward `gretap` and `ip6gretap`, including MAC-envelope validation and dual-span coexistence; important symbols are `test_{gretap,ip6gretap}`, `test_span_gre_mac()`, and `test_two_spans()`; it depends on `mirror_lib.sh`, `mirror_gre_lib.sh`, and `mirror_gre_topo_lib.sh` for topology, capture, and mirror helpers; integration role is the canonical GRE mirror scenario that other specialized mirror tests mutate.
