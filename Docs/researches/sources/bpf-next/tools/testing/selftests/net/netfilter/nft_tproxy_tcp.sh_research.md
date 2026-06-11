# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/nft_tproxy_tcp.sh

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_tproxy_tcp.sh`
- Purpose: tests TCP transparent proxying for forwarded and locally originated traffic in both IPv4 and IPv6.
- Important symbols/configuration: namespaces `ns1/ns2/ns3/nsrouter`; central `test_tproxy()` synthesizes nft rules, policy routing (`fwmark 1 table 100`), a transparent echo proxy on port `12345`, and backend servers on `ns2/ns3` port `8080`.
- Dependencies: `lib.sh`, `nft`, `socat`, policy routing support, `ip netns`, `ss`.
- Integration role: verifies that only traffic to `ns2:8080` is intercepted and echoed back by the tproxy listener, while traffic to `ns3` reaches the real server; also distinguishes local-output interception from forwarded interception by adding an output hook only in `"local"` mode.
- Risks: timing-sensitive listener startup; cleanup removes fwmark rules but does not explicitly flush nft rules inside `test_tproxy()` beyond overwriting with `flush ruleset`; output expectations depend on `socat` behavior and transparent socket support.
- Study notes: the core pattern is `tproxy $ip_proto to :12345 meta mark set 1 accept` plus a local route to the original destination in table `100`; this is a compact example of nft tproxy plumbing.
