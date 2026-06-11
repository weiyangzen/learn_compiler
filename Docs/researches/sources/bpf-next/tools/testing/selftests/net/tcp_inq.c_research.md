# Research: sources/bpf-next/tools/testing/selftests/net/tcp_inq.c

Source group: `group-004655-6b62a63de3f6`
Grouped report: `Docs/researches/groups/group-004655-6b62a63de3f6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_inq.c`
- Purpose: minimal example/selftest for `TCP_INQ` and `TCP_CM_INQ`, verifying that the ancillary data reports unread bytes remaining in the receive queue.
- Important symbols/config: defaults to IPv6 loopback and port `4974`; `BUF_SIZE = 8192`, `CMSG_SIZE = 32`; `setup_loopback_addr()` populates AF_INET or AF_INET6 loopback addresses.
- Flow: a server thread accepts one connection, sends `BUF_SIZE` bytes, sleeps one second before FIN to avoid the documented off-by-one effect around FIN, and closes; the client enables `TCP_INQ`, receives half the payload with `recvmsg()`, extracts the `TCP_CM_INQ` cmsg, and expects the remainder size.
- Dependencies: pthreads plus `error(3)`-style fatal exits; uses fallback definitions for `TCP_INQ`/`TCP_CM_INQ`.
- Integration role: more example-like than exhaustive; it demonstrates the control message contract and verifies kernel/userspace header availability.
- Risks/study notes: the server uses `struct sockaddr_in` in `accept()` even when `family` is IPv6, which is harmless here because peer address contents are unused but not a generic pattern to copy.
