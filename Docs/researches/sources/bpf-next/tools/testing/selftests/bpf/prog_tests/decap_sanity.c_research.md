# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/decap_sanity.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/decap_sanity.c`
- Purpose: simple TC egress sanity test for decapsulation/checksum adjustment. It creates a netns, attaches `decap_sanity` on loopback egress, sends one IPv6 UDP packet, then checks checksum-state booleans in BSS.
- Dependencies/integration: depends on `decap_sanity.skel.h`, `network_helpers.h`, netns setup, and TC hook APIs. Risks/study notes: narrow positive-path coverage; useful mainly as a checksum-state regression check.
