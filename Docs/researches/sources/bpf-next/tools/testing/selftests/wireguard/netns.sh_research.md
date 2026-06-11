# Research: sources/bpf-next/tools/testing/selftests/wireguard/netns.sh

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/wireguard/netns.sh`
- Purpose: exhaustive end-to-end WireGuard functional test across multiple network-namespace topologies, covering routing, roaming, MTU, NAT, crypto-RPF, nested tunnels, netlink IPC, lifetime cleanup, and more.
- Important symbols/config: namespace names `netns0/1/2`; helper wrappers `n0/n1/n2`, `ip0/ip1/ip2`, `waitiperf`, `waitncatudp`, `waitiface`; generated WireGuard keys and PSK; `configure_peers()` and `tests()` as reusable setup/traffic primitives.
- Dependencies: `bash` with `extglob`, `ip netns`, `wg`, `iperf3`, `ping/ping6`, `ss`, `ncat`, `iptables`, `/dev/kmsg`, and root/sysctl access.
- Integration role: this is the primary scenario script later embedded into the QEMU initramfs; it validates both data-plane behavior and control-plane correctness by checking `wg show`, `ip -stats`, sysctls, endpoint migration, and object destruction logs.
- Risks: highly stateful and timing-sensitive; mutates global sysctls like `/proc/sys/net/core/message_cost`, IPv4 forwarding, conntrack timeouts, rp_filter, DAD, etc.; many assertions depend on exact byte counters, endpoint strings, and kmsg lifecycle messages.
- Study notes: the script intentionally tolerates one known cross-namespace routing-loop limitation by printing a large error banner but continuing; later sections reconfigure the topology repeatedly instead of spawning fresh namespaces for each subtest.
