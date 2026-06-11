# Research: sources/bpf-next/tools/testing/selftests/net/af_unix/scm_inq.c

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/af_unix/scm_inq.c`
Tests `SO_INQ`/`SCM_INQ` ancillary data on AF_UNIX sockets. `send_chunks()` queues 100 fixed-size messages, `recv_chunks()` verifies each `recvmsg()` carries an `SCM_INQ` cmsg whose integer matches `ioctl(SIOCINQ)`, and only `SOCK_STREAM` is expected to support `SO_INQ` (`SOCK_DGRAM`/`SOCK_SEQPACKET` should fail with `ENOPROTOOPT`). Dependencies are `linux/sockios.h`, ancillary-data handling, and nonblocking UNIX socketpairs. ABI risk area is exact cmsg emission and per-socket-type support.
