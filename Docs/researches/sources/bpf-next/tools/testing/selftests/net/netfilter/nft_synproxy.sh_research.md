# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/nft_synproxy.sh

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_synproxy.sh`
- Purpose: verifies nftables `synproxy` can proxy TCP handshakes and still allow an `iperf3` transfer through a forwarding namespace that otherwise drops SYNs.
- Important symbols/configuration: namespaces `nsr/ns1/ns2`; router enables IPv4 forwarding on both veths and sets `nf_conntrack_tcp_loose=0`; nft table `inet filter` uses `notrack` on SYNs in prerouting and `synproxy mss 1460 sack-perm timestamp` in forward.
- Dependencies: `lib.sh`, `nft`, `iperf3`, `nf_conntrack` module, `ip netns`.
- Integration role: narrow functional test for the nft synproxy statement in a routed topology, ensuring the data path works rather than only rule insertion.
- Risks/study notes: IPv4-only; hardcoded MSS/options; relies on `iperf3` server startup timing (`sleep 1`); if baseline routing or conntrack state is off, the failure mode can look like generic transport failure instead of synproxy-specific breakage.
