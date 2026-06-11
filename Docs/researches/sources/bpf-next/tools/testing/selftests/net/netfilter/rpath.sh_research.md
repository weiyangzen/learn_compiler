# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/rpath.sh

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/rpath.sh`
- Purpose: validates reverse-path filtering matches in iptables, ip6tables, and nftables, including operation when the receiving interface is enslaved to a VRF.
- Important symbols/configuration: detects legacy/current iptables binaries and nft; builds two-netns topology with normal path (`v0`) and asymmetric return path (`d0`); helper checks `ipt_zero_rule()`, `ipt_zero_reverse_rule()`, `nft_zero_rule()`, and `testrun()`.
- Dependencies: `lib.sh`, at least one of `iptables`, `ip6tables`, or `nft`; `ip netns`, `vrf`, `dummy`, neighbor manipulation.
- Integration role: cross-framework consistency test for rpfilter semantics, using both direct match and inverted match counters.
- Risks: expects exact rule-counter text formats from iptables/nft list commands; uses manual permanent neighbors to avoid ND/ARP dependence; nft counters are reset by deleting and replaying the table, which is clever but brittle.
- Study notes: the nft equivalent of rpfilter is `fib saddr . iif oif exists`; the test explicitly distinguishes martian traffic from normal routed traffic.
