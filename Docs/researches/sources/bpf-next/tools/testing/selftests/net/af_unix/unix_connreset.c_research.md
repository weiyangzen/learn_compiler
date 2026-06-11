# Research: sources/bpf-next/tools/testing/selftests/net/af_unix/unix_connreset.c

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/af_unix/unix_connreset.c`
Documents and tests AF_UNIX close/EOF/`ECONNRESET` behavior for stream, seqpacket, and datagram sockets. The three tests cover normal peer close, peer close with unread data, and server close before `accept()` on connection-oriented sockets. Integration role is strong as a behavioral contract: stream/seqpacket should EOF on clean close and `ECONNRESET` on unread-data/reset paths, while datagram should stay at `EAGAIN`. Risk is low; this is a straightforward regression harness.
