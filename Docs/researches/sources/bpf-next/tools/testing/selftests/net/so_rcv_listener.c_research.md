# Research: sources/bpf-next/tools/testing/selftests/net/so_rcv_listener.c

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/so_rcv_listener.c`
- Purpose: UDP ancillary-data test for listener-side receive metadata, covering `SO_RCVMARK` and `SO_RCVPRIORITY`.
- Important symbols/configuration: CLI picks either `SO_MARK`/`SO_RCVMARK` via `-M` or `SO_PRIORITY`/`SO_RCVPRIORITY` via `-P`; receiver binds IPv4 or IPv6 based on whether the host string contains `:`; `recvmsg()` scans control messages and validates the received value against `opt.val`.
- Dependencies/integration: relies on Linux socket options `SO_RCVMARK` and `SO_RCVPRIORITY`, plus a cooperating sender not shown here.
- Risks/study notes: input family detection is simplistic but sufficient for literal addresses; the test only checks receipt-side cmsg propagation and not any routing or sender-side setup.
