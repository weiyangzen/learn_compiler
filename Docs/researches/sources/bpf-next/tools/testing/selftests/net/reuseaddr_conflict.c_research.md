# Research: sources/bpf-next/tools/testing/selftests/net/reuseaddr_conflict.c

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/reuseaddr_conflict.c`
- Purpose and role: focused regression test for mixed IPv4/IPv6 `SO_REUSEADDR` port binding behavior on the same port.
- Important symbols and dependencies: `open_port(ipv6, any)` sets `SO_REUSEADDR`, optionally `IPV6_V6ONLY`, binds to specific or wildcard addresses, and for specific-address sockets calls `listen()`. `main()` encodes the expected failure/success sequence.
- Risks and study notes: the comments mention “reuseport” in error text, but the actual option under test is `SO_REUSEADDR`; keep that mismatch in mind when reading failures. Scope is narrow and intentionally sequence-sensitive.
