# Research: sources/bpf-next/include/net/selftests.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/selftests.h`
- Purpose: in-kernel network selftest support API, mainly for ethtool loopback-style tests.
- Important symbols: `struct net_packet_attrs`, `struct net_test_priv`, packed `struct netsfhdr`, packet constants, and config-gated APIs `net_test_get_skb()`, `net_selftest()`, `net_selftest_get_count()`, `net_selftest_get_strings()`.
- Dependencies/integration: works with `ethtool_test`, `net_device`, skb generation, packet handlers, and completion-based result collection.
- Risks: test packet metadata is rich enough to exercise VLANs, queue mapping, checksum faults, and size bounds; production code must tolerate stubs when `CONFIG_NET_SELFTESTS` is off.
- Study notes: good example of kernel feature gating pattern: real implementations under config, benign no-op stubs otherwise.
