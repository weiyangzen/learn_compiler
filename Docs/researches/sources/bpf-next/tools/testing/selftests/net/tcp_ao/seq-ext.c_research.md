# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/seq-ext.c

Source group: `group-004655-6b62a63de3f6`
Grouped report: `Docs/researches/groups/group-004655-6b62a63de3f6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/seq-ext.c`
- Purpose: validates TCP-AO sequence-extension behavior across 32-bit SEQ rollover after migrating a live connection to new sockets/ports.
- Important symbols/config: `nr_packets = 1000`, `msg_len = 1000`, `quota = 1,000,000`; `test_adjust_seqs()` moves `img->in.seq`/`img->out.seq` close to `UINT32_MAX` and updates related window-tracking fields.
- Restore logic: both peers checkpoint state, kill the original socket, increment port numbers, adjust sequence numbers, restore with `test_sk_restore()`, and continue traffic through rollover.
- Verification: expects `TCPAOGood` to increase, `TCPAOBad` to stay zero, and post-run `struct tcp_ao_repair` to show non-zero `snd_sne` and `rcv_sne`; server additionally sets explicit `trace_ao_event_sne_expect()` expectations for send/receive SNE updates on both directions.
- Dependencies: same TCP-AO repair helpers plus traffic/counter helpers from the library.
- Risks/study notes: the test’s correctness depends on moving the flow to a new port so delayed old packets do not poison AO validation; `test_adjust_seqs()` only edits visible TCP repair state fields, so understanding which fields drive rollover handling is central.
