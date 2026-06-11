# Research: sources/bpf-next/tools/testing/selftests/net/tfo.c

Source group: `group-004656-35053edc130c`
Grouped report: `Docs/researches/groups/group-004656-35053edc130c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tfo.c`
Purpose: tiny client/server helper used by passive TCP Fast Open tests.

Important symbols/config:
- Global config: `cfg_server`, `cfg_client`, `cfg_port`, `cfg_addr`, `cfg_outfile`.
- `parse_address()` accepts IPv6 or converts IPv4 into an IPv4-mapped IPv6 address in `sockaddr_in6`.
- `run_server()` enables `TCP_FASTOPEN`, accepts one connection, reads `SO_INCOMING_NAPI_ID`, consumes one payload read, and writes the NAPI ID to `cfg_outfile`.
- `run_client()` uses `sendto(..., MSG_FASTOPEN, ...)` on an unconnected socket.

Dependencies:
- Standard socket APIs plus `TCP_FASTOPEN` and `SO_INCOMING_NAPI_ID`.

Integration role:
- Provides the observable side effect for `tfo_passive.sh`: the accepted passive-TFO socket should report a nonzero incoming NAPI ID.

Risks:
- No explicit validation that exactly one of `-s` or `-c` was supplied.
- Server mode effectively requires `-o`, but that is only enforced indirectly by `fopen()`.
- The read result is ignored beyond failure/non-failure.

Study notes:
- The IPv6 socket choice is deliberate so one codepath can handle both IPv6 and IPv4-mapped addresses.
