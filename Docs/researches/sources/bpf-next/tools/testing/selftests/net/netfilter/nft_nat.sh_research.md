# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/nft_nat.sh

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_nat.sh`
- Purpose: broad NAT regression suite covering local DNAT, port-only DNAT, masquerade, redirect, port-shadowing mitigations, stateless rewrite, and DNAT clash behavior across IPv4/IPv6 and `ip`/`ip6`/`inet` families.
- Important symbols/configuration: `test_inet_nat` gates `inet` family subtests; shared filter counters/maps in every namespace classify traffic by peer IP; helpers like `check_counters()`, `check_ns0_counters()`, `reset_counters()`, `listener_ready()`, `file_cmp()`.
- Dependencies: `lib.sh` for namespace helpers and busywait; `nft`, `ip netns`, `ping`, `socat`, optionally `conntrack`; several tests rely on NAT hooks, conntrack, fragment handling, and nft maps/sets.
- Integration role: acts as the main end-to-end nftables NAT functional suite, using namespace `ns0` as router/local origin and `ns1/ns2` as peers to validate both datapath behavior and counter visibility.
- Risks: many checks hardcode exact byte counts (`84`, `104`, `4164`), so packet format changes can break tests; some tests mutate global rulesets with `flush ruleset`; heavy use of background `socat`/timeouts can expose timing flakes.
- Study notes: `test_port_shadow*()` is useful for conntrack/NAT corner cases; `test_stateless_nat_ip()` shows pre-defrag stateless address rewrite via nft maps; `test_dnat_clash()` focuses on UDP conntrack stability when destination changes across steps.
