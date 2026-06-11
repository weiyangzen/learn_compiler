# Research: sources/bpf-next/tools/testing/selftests/net/udpgso.c

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/udpgso.c`
- Purpose: regression matrix for `UDP_SEGMENT` behavior over IPv4/IPv6, covering success/failure boundaries, connected vs connectionless mode, msg_more, and optional setsockopt API.
- Important symbols/config: `testcases_v4`, `testcases_v6`, `send_one`, `run_one`, `run_all`, `run_test`; constants derive MSS/max payload from MTU 1500.
- Dependencies/integration: exercised by `udpgso.sh`; uses plain UDP sockets and optional `UDP_SEGMENT` cmsg or socket option.
- Risks/study notes: if no `-4`/`-6` options are passed, no tests run yet program still prints `OK`; expectations are tightly tied to local MTU assumptions and local receive semantics.
