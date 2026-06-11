# Research: sources/bpf-next/tools/testing/selftests/net/psock_lib.h

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/psock_lib.h`
- Purpose and role: common helper header for packet-socket tests, mainly a classic BPF filter plus deterministic UDP loopback traffic generation.
- Important symbols and dependencies: traffic constants (`DATA_LEN`, `DATA_CHAR`, `PORT_BASE`), `pair_udp_setfilter()` attaches a classic socket filter matching the crafted traffic, `pair_udp_open()`, `pair_udp_send_char()`, `pair_udp_send()`, `pair_udp_close()`.
- Risks and study notes: helpers `exit(1)` on failure, so callers treat them as fatal infrastructure. The BPF filter comments are valuable because later tests assume exact offsets/lengths derived here.
