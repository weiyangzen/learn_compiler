# Research: sources/bpf-next/tools/testing/selftests/net/ip_local_port_range.c

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ip_local_port_range.c`
- Purpose: kselftest coverage for per-socket `IP_LOCAL_PORT_RANGE` behavior across IPv4/IPv6 and TCP/UDP/SCTP/MPTCP.
- Important symbols/configuration:
  - `pack_port_range()` / `unpack_port_range()` encode the low/high 16-bit ports into a 32-bit sockopt payload.
  - Helpers: `get_so_domain()`, `bind_to_loopback_any_port()`, `get_sock_port()`, `get_ip_local_port_range()`.
  - Fixture variants cover AF_INET/AF_INET6 with stream/datagram plus SCTP and MPTCP stream protocols.
  - Tests cover invalid sockopt sizes/values, out-of-netns-range behavior, single-port ranges, full exhaustion of 8 ports, late bind with `IP_BIND_ADDRESS_NO_PORT`, and `getsockopt()` round-trip.
- Dependencies/integration:
  - Uses `kselftest_harness.h`.
  - Assumes namespace-level ephemeral range is preset to `[40000, 49999]`; wrapper script establishes that invariant.
- Risks/notes:
  - `late_bind` test intentionally expects SCTP failures via `XFAIL_ADD`.
  - Socket creation for `late_bind` hardcodes protocol `0`, so it exercises plain TCP/UDP behavior even in variants where protocol is specialized elsewhere.
  - Good study case for how per-socket range interacts with clamping, bind exhaustion, and late port assignment.
