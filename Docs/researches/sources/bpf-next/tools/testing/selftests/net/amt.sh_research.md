# Research: sources/bpf-next/tools/testing/selftests/net/amt.sh

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/amt.sh`
End-to-end AMT tunnel topology test using four namespaces: listener, gateway, relay, source. The script configures veths, AMT gateway/relay devices, multicast routes via `smcrouted`, IPv4/IPv6 forwarding and TTL/HL mangling, then validates relay discovery and multicast delivery including large “torture” streams. Dependencies are extensive: `ip`, `iptables`, `ip6tables`, `smcrouted`, `smcroutectl`, `socat`, `nc`, `jq`, and `lib.sh`. Risks are environmental flakiness and high setup complexity; this is more system-integration coverage than minimal unit testing.
