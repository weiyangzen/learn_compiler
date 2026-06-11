# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/lib.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/lib.sh`
Purpose: the central shell helper library for forwarding selftests, spanning netif discovery/creation, VRFs, VLANs, tunnels, sysctl/MTU save-restore, tc/ethtool/stat helpers, tcpdump capture, multicast payload generation, and generic ping/mirror/learning/flood tests; important symbols/config are `NETIFS`, `TARGETS`, `simple_if_*`, `vrf_*`, `tunnel_*`, `vlan_*`, `forwarding_*`, `mirror`-adjacent capture helpers, and the many environment toggles like `NETIF_CREATE`, `TC_FLAG`, `REQUIRE_MZ`; it depends on the parent selftests `../lib.sh` for result bookkeeping primitives and on external tools such as `ip`, `tc`, `jq`, `mausezahn`, `tcpdump`, and optionally `teamd`/`smcrouted`; study notes: it is extremely stateful and global-variable driven, so cleanup symmetry is critical, and many downstream scripts implicitly depend on global names like `h1`, `h2`, `swp1`, `swp2`.
