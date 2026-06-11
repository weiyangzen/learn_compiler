# Research: sources/bpf-next/tools/testing/selftests/landlock/common.h

Source group: `group-004630-6552db5f0b15`
Grouped report: `Docs/researches/groups/group-004630-6552db5f0b15_research.md`

## `sources/bpf-next/tools/testing/selftests/landlock/common.h`
- Purpose: shared Landlock selftest support utilities for capability management, FD passing, ruleset enforcement, and socket/address setup.
- Important symbols/config: helper binary path constants (`bin_sandbox_and_launch`, `bin_wait_pipe`, `bin_wait_pipe_sandbox`); capability helpers `_init_caps`, `disable_caps`, `drop_caps`, `set_cap`, `clear_cap`, `set_ambient_cap`; IPC helpers `send_fd`/`recv_fd`; networking structs `protocol_variant` and `service_fixture`.
- Dependencies/integration: pulls in libcap, securebits, sockets, wait APIs, kselftest harness macros, and `wrappers.h`. This header underpins both base and audit Landlock tests.
- Integration role: centralizes repeated test patterns such as enforcing `PR_SET_NO_NEW_PRIVS` before `landlock_restrict_self()`, constructing abstract UNIX socket addresses, and temporarily shaping process capabilities for privileged test setup.
- ABI/binary-relevant details: `send_fd`/`recv_fd` exercise SCM_RIGHTS transport; securebits setup (`SECBIT_NOROOT|LOCKED`) ensures tests do not accidentally inherit root privilege shortcuts.
- Risks: capability mutations affect whole-process state and require disciplined fixture scoping; helper binary paths are relative and assume execution from the selftests output directory.
- Study notes: understanding this file reduces noise when reading tests because many seemingly “magic” capability and IPC operations are abstracted here.
