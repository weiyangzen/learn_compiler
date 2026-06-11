# Research: sources/binutils-gdb/gdb/unittests/parse-connection-spec-selftests.c

Source group: `group-000398-7405ee05b8b4`
Grouped report: `Docs/researches/groups/group-000398-7405ee05b8b4_research.md`

## `sources/binutils-gdb/gdb/unittests/parse-connection-spec-selftests.c`
- Purpose: table-driven tests for `parse_connection_spec` over unprefixed and protocol-prefixed IPv4/IPv6 address forms, including bracketed IPv6 and malformed specs.
- Important symbols: `parse_conn_test`, `conn_test[]`, `INIT_*` macros, `test_conn`.
- Dependencies: `gdbsupport/netstuff.h`, socket-family/protocol constants from system networking headers, `parsed_connection_spec`.
- Integration role: validates front-end parsing into `host_str`, `port_str`, and `addrinfo` hint fields used before socket resolution.
- Risks/study notes: test coverage documents ambiguous parsing behavior, e.g. unbracketed IPv6 with port and default `"localhost"` when only a port is supplied; some “only host” prefixed IPv6 cases are commented out, indicating known unsupported or deferred behavior.
