# Research: sources/bpf-next/tools/testing/selftests/drivers/net/napi_id_helper.c

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/napi_id_helper.c`
- Purpose: helper server for `napi_id.py` that accepts one TCP connection and verifies `SO_INCOMING_NAPI_ID` returns a nonzero ID.
- Important symbols/config: `getaddrinfo(argv[1], argv[2])`, passive TCP socket, `getsockopt(... SO_INCOMING_NAPI_ID ...)`, `ksft_ready()` / `ksft_wait()` synchronization hooks.
- Integration role: provides the kernel-facing assertion that Python cannot easily express directly; exits nonzero on address, socket, bind/listen/accept, or getsockopt failure.
- Dependencies: libc socket APIs, `../../net/lib/ksft.h`.
- Risks: no explicit `argc` validation; some error paths leak `server`; `accept(server, NULL, 0)` is unusual but valid because addr args are unused.
- Study notes: the core assertion is simple: NAPI ID must exist and be nonzero for the accepted socket.
