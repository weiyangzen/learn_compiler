# Research: sources/bpf-next/tools/testing/selftests/net/timestamping.c

Source group: `group-004656-35053edc130c`
Grouped report: `Docs/researches/groups/group-004656-35053edc130c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/timestamping.c`
Purpose: diagnostic/demo program for Linux socket timestamping, especially around PTP multicast traffic.

Important symbols/config:
- Hardcoded PTP payloads: `sync` (PTPv1) and `sync_v2` (PTPv2).
- CLI enables combinations of `SO_TIMESTAMP`, `SO_TIMESTAMPNS`, `SO_TIMESTAMPING` flags, `SIOCGSTAMP`, `SIOCGSTAMPNS`, `IP_MULTICAST_LOOP`, and `PTPV2`.
- `sendpacket()` transmits one multicast PTP event message.
- `printpacket()` decodes ancillary data for `SO_TIMESTAMP*`, `IP_RECVERR`, and `IP_PKTINFO`.
- `main()` configures HWTSTAMP via `SIOCSHWTSTAMP`, binds UDP port `319`, joins `224.0.1.130`, and loops forever sending every 5 seconds while polling both normal data and the error queue.

Dependencies:
- Timestamping UAPI headers: `linux/net_tstamp.h`, `linux/errqueue.h`, `linux/sockios.h`.
- Driver support for `SIOCSHWTSTAMP` if hardware timestamping is requested.

Integration role:
- More of a developer exerciser than an automated selftest; it demonstrates the kernel/user ABI for timestamp delivery.

Risks:
- IPv4-only and infinite-looping.
- Assumes the interface has an IPv4 address and may fail on drivers that reject certain hwtstamp transitions.
- Output is informational, not pass/fail structured.

Study notes:
- Good source for ancillary-message layouts and the distinction between regular receive timestamps and TX/error-queue timestamp reporting.
