# Research: sources/bpf-next/tools/testing/selftests/net/af_unix/msg_oob.c

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/af_unix/msg_oob.c`
Large behavioral matrix for AF_UNIX vs TCP out-of-band semantics. The fixture builds both a UNIX socketpair and a loopback TCP connection, then helper routines compare `send/recv(MSG_OOB)`, `SIGURG`, `EPOLLPRI`, `SIOCATMARK`, `SO_OOBINLINE`, and reset behavior under peek/non-peek variants. Integration role is as a conformance/regression oracle: AF_UNIX behavior is continuously compared to TCP, with `tcp_compliant` selectively disabled where Linux intentionally diverges. Study notes: many comments explicitly document expected divergences; this file is valuable as executable spec for obscure OOB edge cases.
