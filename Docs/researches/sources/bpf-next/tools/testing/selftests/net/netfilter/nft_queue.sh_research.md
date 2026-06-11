# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/nft_queue.sh

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_queue.sh`
- Purpose: exhaustive nfqueue selftest covering all hooks, multiple base chains, bypass vs drop semantics, TCP/UDP/SCTP handling, requeueing, VRF, stress, GRO/conntrack preservation, and queue teardown races.
- Important symbols/configuration: namespaces `ns1/ns2/ns3/nsrouter`; `load_ruleset()` installs queue rules across prerouting/input/forward/output/postrouting; `load_counter_ruleset()` prevents reinjection ambiguity; numerous targeted tests (`test_tcp_forward`, `test_udp_nat_race`, `test_udp_gro_ct`, `test_queue_stress`, `test_queue_removal`).
- Dependencies: `lib.sh`, local helper binaries `./nf_queue` and `./connect_close`, `nft`, `socat`, `ss`, `ethtool`, `modprobe sctp`; some tests need SCTP support and `nfnetlink_queue` module autoloading.
- Integration role: validates both nft queue statement semantics and kernel nfqueue/conntrack behavior under reinjection, delay, segmentation, and high concurrency.
- Risks: one of the flakiest-looking scripts here due to background listeners, large temp files, race-sensitive conntrack expectations, stress loads, and kernel-taint checks; it frequently `flush ruleset`, so it assumes strong control over namespace state.
- Study notes: `nf_queue_wait()` polling `/proc/self/net/netfilter/nfnetlink_queue` is the readiness primitive; `test_udp_gro_ct()` is especially valuable for studying GRO + software segmentation + skb conntrack retention across userspace queueing.
