# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockmap_strp.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockmap_strp.c`
- Purpose: validates `strparser` interaction with sockmap stream parsing, including packet framing, partial reads, pre-existing queued data, multiple packets per skb, and verdict-based forwarding.
- Important symbols: framing constants `STRP_PKT_*`; `sockmap_strp_init()` selects parser/verdict variants and attaches them; `sockmap_strp_consume_pre_data()` encodes a known `EAGAIN`/workqueue delay expectation.
- Dependencies: `sockmap_helpers.h`, `test_sockmap_strp.skel.h`, `test_skmsg_load_helpers.skel.h`, TCP `TCP_NODELAY`, and generic socket-pair helpers.
- Integration role: this is a pure userspace harness around parser/verdict BPF programs, using map insertion of peer sockets to switch sockets onto the parser path.
- Risks/study notes: timing-sensitive behavior is baked into tests via `sleep(1)` and `recv_timeout`; only TCP/TCPv6 stream cases are covered even though helpers are parameterized; payload validation assumes fixed 10-byte framed packets.
