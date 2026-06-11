# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/router.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router.sh`
Purpose: routed-path selftest covering normal IPv4/IPv6 forwarding plus edge cases such as class-E source addresses, multicast MAC mismatch, source-equals-destination, and IPv4 link-local source/destination behavior; important symbols are manual `vrf-h1/vrf-h2` setup, `router_create()`, `start_mcd()/kill_mcd()`, and the specialized tests using tc egress probes on `$rp2`; it depends on `lib.sh`, `tc_common.sh`, and multicast control tools `smcrouted`/`smcroutectl`; study notes: several tests temporarily disable rp_filter to isolate pure forwarding behavior, and `kill_mcd()` uses `pkill $MCD`, which is coarse-grained if multiple daemons exist.
