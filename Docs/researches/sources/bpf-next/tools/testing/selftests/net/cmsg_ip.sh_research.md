# Research: sources/bpf-next/tools/testing/selftests/net/cmsg_ip.sh

Source group: `group-004640-5bf168eb5524`
Grouped report: `Docs/researches/groups/group-004640-5bf168eb5524_research.md`

## `sources/bpf-next/tools/testing/selftests/net/cmsg_ip.sh`
- Purpose: script suite for per-packet IP/IPv6 control-message behavior, primarily exercising `cmsg_sender`.
- Important symbols/configuration: namespace/dummy-link setup, `check_result()`, `test_dscp()`, and `test_ttl_hoplimit()`; loops cover override mode (`setsock`, `cmsg`, `both`, `diff`), protocol kind (`u/U/i/r`), and IPv4/IPv6 option families such as DONTFRAG, TOS/TCLASS, TTL/HOPLIMIT, and basic IPv6 extension headers.
- Dependencies/integration: requires `lib.sh`, `tcpdump --immediate-mode`, `ip netns`, and the local `./cmsg_sender` binary. Packet-field verification is done by reading a temp pcap back through `tcpdump -r`.
- Risks/study notes: timing-sensitive (`sleep 0.05`, loop until background `tcpdump` exits); test outcomes depend on exact `cmsg_sender` exit codes; the final IPv6 exthdr loop logs `$prot` without reassigning it in that scope, so result labels may be stale.
