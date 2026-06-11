# Research: sources/bpf-next/tools/testing/selftests/liveupdate/luo_test_utils.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/liveupdate/luo_test_utils.c`
Purpose: shared LUO userspace support library for device open, session create/retrieve/finish, memfd preserve/restore, stage tracking, daemonization, and CLI stage parsing.

Important symbols/configuration: `luo_open_device()`, `luo_create_session()`, `luo_retrieve_session()`, `create_and_preserve_memfd()`, `restore_and_verify_memfd()`, `luo_session_finish()`, `create_state_file()`, `restore_and_read_stage()`, `daemonize_and_wait()`, `luo_test()`.

Dependencies: `linux/liveupdate.h` structs/ioctls, `memfd_create`, `mmap`, `sysconf(_SC_PAGE_SIZE)`, `getopt_long`, kselftest exit helpers.

Integration role: central abstraction layer so individual LUO tests stay declarative; `luo_test()` decides stage by attempting to retrieve a designated state session.

Risks: `create_state_file()` intentionally leaks the state session FD until reboot; `restore_and_read_stage()` reads from current file offset without explicit seek; error propagation often relies on ambient `errno`, which can be stale after non-failing library calls.

Study notes: preserved memfds are written through shared mappings before preserve, implying LUO is expected to preserve backing object identity rather than copied bytes.
