# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_do_redirect.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_do_redirect.c`
- Purpose: tests live-frame XDP redirect/TX/PASS behavior, max test-run packet sizes, and namespace-based redirect-by-ifindex connectivity.
- Important symbols/config: `test_xdp_do_redirect()` builds a veth pair in a netns, enables IPv6 forwarding and GRO, attaches counting XDP/TC programs from `test_xdp_do_redirect.skel`, runs a redirecting XDP program `NUM_PKTS` times with live frames and metadata, then checks BSS packet counters; `test_max_pkt_size()` probes allowed synthetic frame size limits.
- Dependencies/integration: relies on `test_xdp_do_redirect.skel.h`, `xdp_dummy.skel.h`, XDP feature queries, TC attach helpers, and namespace helpers.
- Risks/study notes: the first scenario is a deadlock regression test around live-frame redirect on the same CPU; the later `test_xdp_index_redirect()` path builds three namespaces and validates simple ping forwarding using XDP ifindex redirects.
