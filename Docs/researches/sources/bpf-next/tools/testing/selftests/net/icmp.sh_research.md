# Research: sources/bpf-next/tools/testing/selftests/net/icmp.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/icmp.sh`
Purpose: Verifies that an ICMP unreachable generated in a namespace with no IPv4 address uses RFC 7600 dummy source address `192.0.0.8` instead of `0.0.0.0`.

Important symbols/configuration: Builds two namespaces joined by a veth, assigns only IPv6 addressing to `ns2`, installs v4-via-v6 routes between them, and enables `net.ipv4.ip_forward=1` plus `icmp_ratelimit=0` on `ns2`. It then pings an unreachable IPv4 destination from `ns1` while `tcpdump` captures the returned ICMP error, parses the source IP with `awk`, and compares it to `192.0.0.8`.

Dependencies: `lib.sh`, `ip`, `ping`, `tcpdump`, `awk`.

Integration role: Narrow regression for IPv4 ICMP source-address selection in unusual IPv4-over-IPv6 forwarding setups.

Risks: Output parsing depends on tcpdump’s format. The test races a background ping against a capture with timeout, though the explicit timeout mitigates hangs.

Study notes: The topology is intentionally sparse: the absence of any IPv4 address in `ns2` is the behavior trigger.
