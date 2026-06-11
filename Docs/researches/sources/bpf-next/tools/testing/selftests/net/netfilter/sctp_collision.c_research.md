# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/sctp_collision.c

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/sctp_collision.c`
- Purpose: small SCTP reproducer for simultaneous-connect/collision behavior between a “server” and “client”.
- Important symbols/configuration: CLI requires `server|client LOCAL_IP LOCAL_PORT REMOTE_IP REMOTE_PORT`; uses one `SOCK_SEQPACKET` SCTP socket, binds, listens, sets `SO_RCVTIMEO` to 25s, then both sides call `connect()` with carefully placed `sleep/usleep`.
- Dependencies: SCTP socket support and libc networking headers.
- Integration role: helper binary for selftests that need to recreate SCTP INIT/INIT_ACK timing issues and verify message exchange survives.
- Risks: timing-driven by fixed sleeps; uses `inet_addr()`/`atoi()` without validation; server calls `listen()` then `connect()` on the same socket, which is unusual and intentional for the test scenario.
- Study notes: the comments explain the sequencing goal better than the code structure does; message payload is just `"hello"`.
