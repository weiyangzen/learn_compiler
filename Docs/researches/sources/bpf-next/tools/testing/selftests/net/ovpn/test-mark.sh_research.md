# Research: sources/bpf-next/tools/testing/selftests/net/ovpn/test-mark.sh

Source group: `group-004651-6e2e05316312`
Grouped report: `Docs/researches/groups/group-004651-6e2e05316312_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ovpn/test-mark.sh`
Purpose: specialized scenario validating socket mark propagation and nftables-based drops for UDP multi-peer mode. Important symbols are `MARK`, `MARK_DROP_COUNTER`, and staged helpers that build the topology, install a marked server socket via `new_multi_peer ... mark`, add/remove nft rules, verify ping failure plus packet counters, and confirm traffic recovery. Dependencies are `nft`, `ping`, namespaces, `ovpn-cli`, and the common library; risks/study notes include brittle parsing of nft counter output via `sed` and deliberate restriction to peers `1`-`3` rather than the full configured peer set.
