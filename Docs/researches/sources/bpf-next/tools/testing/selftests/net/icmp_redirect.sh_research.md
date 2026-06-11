# Research: sources/bpf-next/tools/testing/selftests/net/icmp_redirect.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/icmp_redirect.sh`
Purpose: Complex IPv4/IPv6 redirect and PMTU exception test, with and without VRF, and with legacy routes or nexthop objects.

Important symbols/configuration: `setup()` creates namespaces `h1`, `h2`, `r1`, `r2`, sysctl-tunes hosts to accept redirects and routers to forward/send redirects, and optionally creates VRF `red` on `h1`. It builds a bridged shared segment between `h1`, `r1`, and `r2`, plus a routed link `r1`-`r2` and `r2`-`h2`. `initial_route_legacy`/`replace_route_legacy` and `initial_route_new`/`replace_route_new` program either conventional routes or nexthop IDs so `r1` first routes to `h2` via `eth1`, then changes to redirect via `r2` on the shared segment. `change_h2_mtu` induces PMTU exceptions. `check_exception` inspects cached route entries on `h1` for `redirected` and/or `mtu` state.

Dependencies: `lib.sh`, `ip`, `ping`/`ping6` (or `ping` fallback), VRF and nexthop object support, sysctls, `grep`, `awk`.

Integration role: Regression for host redirect caching semantics and their interaction with PMTU exceptions across IPv4/IPv6, VRF, and route programming modes.

Risks: Output parsing of `ip route get` and `ip -6 route get` is version-sensitive. Some IPv6 checks are marked XFAIL via `log_test`’s `xfail` path. The script is timing-dependent because it relies on kernel cache state after pings and MTU changes.

Study notes: The core scenario is “redirect first, then MTU” and the reverse. The test is less about raw forwarding and more about exception-cache composition and reset behavior.
