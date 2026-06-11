# Research: sources/bpf-next/tools/testing/selftests/net/cmsg_sender.c

Source group: `group-004640-5bf168eb5524`
Grouped report: `Docs/researches/groups/group-004640-5bf168eb5524_research.md`

## `sources/bpf-next/tools/testing/selftests/net/cmsg_sender.c`
- Purpose: reusable packet sender for cmsg/socket-option selftests; it can send UDP, ICMP, or raw traffic with per-send ancillary data and optionally read TX timestamping results.
- Important symbols: `struct options opt` captures all CLI state; `cs_parse_args()` maps flags to socket family/protocol, setsockopt fields, cmsg fields, `SO_TXTIME`, and timestamping; `cs_write_cmsg()` serializes ancillary data; `ca_set_sockopts()` applies persistent socket options; `cs_read_cmsg()` drains `MSG_ERRQUEUE` timestamping and prints relative times.
- Dependencies/integration: used by multiple shell tests in this subset; depends on Linux socket APIs for `SO_MARK`, `SO_PRIORITY`, IPv4 TOS/TTL, IPv6 DONTFRAG/TCLASS/HOPLIMIT, `SCM_TXTIME`, and TX timestamping.
- Risks/study notes: argument parsing uses `atoi()` with little range checking; `getaddrinfo()` and `socket()` error codes are assigned to the opposite enum names (`ERN_SOCK_CREATE` vs `ERN_RESOLVE`); raw-socket setup writes the transport header into the payload buffer and manually sets the destination port/protocol; timestamp reading only runs when `-t` is enabled and assumes Linux error-queue layout.
