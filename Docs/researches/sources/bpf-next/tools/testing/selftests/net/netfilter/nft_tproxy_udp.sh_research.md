# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/nft_tproxy_udp.sh

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_tproxy_udp.sh`
- Purpose: UDP counterpart to the TCP tproxy test, limited to forwarded traffic for IPv4 and IPv6.
- Important symbols/configuration: same 4-namespace topology as the TCP script; `test_tproxy_udp_forward()` sets `prerouting` tproxy rules to intercept only `ns2:8080`; the proxy echoes by relaying between `udp-listen:12345` and `ns1:18888` while binding transparently as `ns2:8080`.
- Dependencies: `lib.sh`, `nft`, `socat`, policy routing, `ip netns`, `ss`.
- Integration role: checks that forwarded UDP datagrams to `ns2` are intercepted and echoed, while traffic to `ns3` or router-originated traffic remains non-proxied.
- Risks: UDP tests are slower (`timeout=15`) and inherently more timing-sensitive; the proxy uses source port `18888` and `shut-none`, so behavior is tightly coupled to `socat` quirks.
- Study notes: unlike the TCP version, this file does not test local-output interception; the proxy setup is a good reference for transparent UDP rebinding semantics in user space.
