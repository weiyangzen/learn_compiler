# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/no_forwarding.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/no_forwarding.sh`
Purpose: negative test ensuring no forwarding occurs between standalone ports, ports in different bridges, or ports in one bridge with different PVIDs; important symbols are the packet send helpers, `vids` stress set, `run_test()`, and `check_rcv()` which always expects absence; it depends on `lib.sh` for tcpdump, pings, VLAN creation, and LL address lookup; study notes: the script is intentionally broad, sending non-IP, IPv4, IPv6, multicast, broadcast, and many VLAN-tagged cases, so runtime is higher but coverage is strong.
