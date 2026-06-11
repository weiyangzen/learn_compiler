# Research: sources/bpf-next/tools/testing/selftests/net/l2tp.sh

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/l2tp.sh`
- Purpose: end-to-end L2TPv3 over IPv4 and IPv6 between two hosts through a router namespace, including optional IPsec transport protection around the outer path.
- Important symbols/configuration:
  - Topology: `host_1`, `router`, `host_2` with loopback identities and routed underlay links.
  - L2TP setup functions: `setup_l2tp_ipv4()` and `setup_l2tp_ipv6()` create tunnels/sessions and add routes toward peer loopback addresses.
  - IPsec setup: `setup_ipsec()` programs symmetric transport-mode ESP policies/states for both IPv4 and IPv6 underlays using AES-GCM.
  - Test execution: `run_ping()` checks base tunnel address reachability and routed loopback reachability for both IPv4 and IPv6; `run_tests()` runs before IPsec, with IPsec, and after teardown.
- Dependencies/integration:
  - Sources `lib.sh`; uses `setup_ns`, `cleanup_ns`, kselftest status vars.
  - Depends on `ip l2tp`, `ip xfrm`, and `ping`/`ping6`.
- Risks/notes:
  - Uses command wrappers (`run_cmd`) for logging but not strict shell `set -e` during test execution, so pass/fail accounting relies on explicit return checks.
  - IPsec coverage is transport-mode only and uses a fixed static key.
  - Good study example for layering: routed underlay, L2TP tunnel device, loopback-reachability overlay, then optional XFRM around the underlay.
