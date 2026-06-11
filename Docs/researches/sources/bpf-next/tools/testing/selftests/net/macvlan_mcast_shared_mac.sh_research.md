# Research: sources/bpf-next/tools/testing/selftests/net/macvlan_mcast_shared_mac.sh

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/macvlan_mcast_shared_mac.sh`
Focused shell regression for multicast delivery to a macvlan bridge port when sender and macvlan share the same source MAC. It creates source/bridge namespaces, a veth pair, a bridge-mode macvlan with `allmulticast on`, uses `tcpdump` in the bridge namespace as the oracle, and sends multicast ICMP from the source namespace. Dependencies are `lib.sh`, `tcpdump`, `ping`, namespace support, and macvlan bridge mode; integration is a narrow reproducer for a multicast forwarding edge case. Risks: timing dependence around background `tcpdump` startup and packet capture count, plus reliance on multicast acceptance behavior. Study note: the test validates L2 delivery rather than successful ping replies.
