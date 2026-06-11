# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/repair.c

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/repair.c`
- Purpose: simplified TCP repair support for checkpointing and restoring established TCP-AO sockets.
- Important symbols/config: `struct tcp_sock_state`, queue helpers around `TCP_REPAIR_QUEUE`, `TCP_QUEUE_SEQ`, `TCP_REPAIR_WINDOW`, and AO-specific `TCP_AO_REPAIR`.
- Core implementation: `__test_sock_checkpoint()` snapshots socket info, queues, repair window, MSS, and timestamp state; `__test_sock_restore()` replays that state onto a repair-enabled socket, restoring queues and options before exiting repair mode. Separate AO checkpoint/restore helpers manage AO-specific repair images.
- Dependencies/integration: exposed through `aolib.h` and used by higher-level AO restoration tests not shown here; depends on privileged TCP repair socket options and related ioctls.
- Risks/study notes: explicitly documented as over-simplified and limited to established sockets; queue restoration uses iterative `send()` chunking and assumes kernel behavior compatible with this narrow test harness rather than full CRIU-grade recovery.
