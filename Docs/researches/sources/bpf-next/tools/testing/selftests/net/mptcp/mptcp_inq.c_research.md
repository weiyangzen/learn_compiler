# Research: sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_inq.c

Source group: `group-004648-ad178ea68de4`
Grouped report: `Docs/researches/groups/group-004648-ad178ea68de4_research.md`

## `sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_inq.c`
- Purpose: standalone selftest binary for `TCP_INQ`/`TCP_CM_INQ` behavior over MPTCP and plain TCP, including queued-byte ioctls and FIN accounting.
- Important symbols/config: global `pf`, `proto_tx`, `proto_rx` select IPv4/IPv6 and TCP vs MPTCP on each side; `parse_opts()` accepts `-6`, `-t tcp|mptcp`, `-r tcp|mptcp`; `server()` enables `TCP_INQ` on the accepted socket.
- Key mechanics: parent forks server/client and coordinates them with an `AF_UNIX` datagram socket; `wait_for_ack()` polls `TIOCOUTQ` and `SIOCOUTQNSD`; `process_one_client()` checks `FIONREAD`, `recvmsg()` control data, large-transfer drain behavior, and EOF/FIN semantics; `get_tcp_inq()` extracts `TCP_CM_INQ` from ancillary data.
- Dependencies: libc/POSIX sockets, `getrandom()`, `ioctl()`, Linux `TCP_INQ`, `TCP_CM_INQ`, `FIONREAD`, `TIOCOUTQ`, `SIOCOUTQNSD`, and MPTCP protocol constants.
- Integration role: called by `mptcp_sockopt.sh` as the focused validation binary for TCP-in-queue support under multiple protocol combinations and address families.
- Risks: timing-sensitive polling loops (`sleep`/`nanosleep`, `alarm(15)`), assert-driven failure handling, and hard-coded loopback port `15432` make it brittle under slow or unusual kernels.
- Study notes: `xgetaddrinfo()` retries with `IPPROTO_TCP` on `EAI_SOCKTYPE`, which is a compatibility path for systems whose resolver metadata does not understand `IPPROTO_MPTCP`; the final FIN is expected to leave `tcp_inq == 1`.
