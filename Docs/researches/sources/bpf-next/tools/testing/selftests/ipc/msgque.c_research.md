# Research: sources/bpf-next/tools/testing/selftests/ipc/msgque.c

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/ipc/msgque.c`
- Purpose: SysV message queue preservation/restore test around queue ID reuse and message content integrity.
- Important symbols: `struct msg1`, `struct msgque_data`, helpers `fill_msgque()`, `dump_queue()`, `check_and_destroy_queue()`, `restore_queue()`.
- Dependencies/config: uses SysV IPC syscalls (`msgget`, `msgsnd`, `msgrcv`, `msgctl`), `/proc/sys/kernel/msg_next_id`, and low-level `kselftest.h` reporting.
- Integration role: validates that a queue can be dumped from kernel state, destroyed, recreated with the same ID, refilled, and revalidated.
- Risks: requires root; `dump_queue()` only scans kernel queue IDs `0..255`, so it assumes the target queue is discoverable in that small range. `restore_queue()` writes the next queue ID globally, which is system-wide state.
- Study notes: message payloads are copied with `MSG_COPY`, so this test depends on kernel support for that flag and skips on `ENOSYS`.
