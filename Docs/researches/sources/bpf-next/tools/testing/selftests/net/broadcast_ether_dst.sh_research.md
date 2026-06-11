# Research: sources/bpf-next/tools/testing/selftests/net/broadcast_ether_dst.sh

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/broadcast_ether_dst.sh`
Verifies that IPv4 broadcast pings emit Ethernet destination `ff:ff:ff:ff:ff:ff`. It sets up a client/server veth pair, installs a static ARP entry for the gateway, captures one ICMP packet with `tcpdump`, and parses the Ethernet destination from the pcap. Dependencies are namespaces, `arp`, `tcpdump`, and `lib.sh`. Integration focus is L2 output correctness for broadcast traffic.
