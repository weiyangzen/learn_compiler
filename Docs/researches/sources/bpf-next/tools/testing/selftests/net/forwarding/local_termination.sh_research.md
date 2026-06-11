# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/local_termination.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/local_termination.sh`
Purpose: comprehensive receive-side acceptance test for local termination of unicast, multicast, link-local, and PTP traffic across standalone, bridged, VLAN, and stacked-VLAN topologies; important symbols/config are the large packet fixtures (`PTP_*`, `LINK_LOCAL_*`), `run_test()`, `check_rcv()`, `mc_join()/mc_send()`, and scenario builders like `standalone`, `test_bridge`, `test_vlan`, and `vlan_over_bridge`; it depends on `lib.sh` for VRF, tcpdump, multicast tools, raw send support, and capability probing such as `has_unicast_flt`; study notes: expectations intentionally vary with hardware unicast filtering and bridge mode, and unknown multicast checks are explicitly marked `xfail`, so this file encodes both intended behavior and known deviations.
