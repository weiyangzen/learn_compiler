# Research: sources/bpf-next/tools/testing/selftests/net/ip6_tunnel.sh

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ip6_tunnel.sh`
- Purpose: basic connectivity test for IPv4-over-IPv6 (`ipip6`) and IPv6-over-IPv6 (`ip6ip6`) tunnels.
- Important symbols/configuration:
  - Two namespaces with a veth transport link.
  - In `ns1`/`ns2`, creates `tunnel4` and `tunnel6` using `ip6tnl` with fixed local/remote IPv6 transport addresses.
  - Verifies reachability with one IPv4 ping and one IPv6 ping through the tunnels.
- Dependencies/integration:
  - Sources `lib.sh` for `setup_ns`, `cleanup_all_ns`.
  - Uses `set -e`, so any failed command aborts the test immediately.
- Risks/notes:
  - Very narrow coverage: only symmetric static tunnels and single-packet reachability.
  - Good minimal reference for `ip6tnl mode ipip6` and `mode ip6ip6` command syntax.
