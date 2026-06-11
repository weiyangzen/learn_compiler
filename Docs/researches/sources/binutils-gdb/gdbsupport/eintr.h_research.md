# Research: sources/binutils-gdb/gdbsupport/eintr.h

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/eintr.h`
Provides `gdb::handle_eintr` plus wrappers like `gdb::waitpid`, `gdb::open`, `gdb::wait`, `gdb::close`, `gdb::read`, `gdb::fcntl`, and `gdb::write` that retry on `EINTR`. It centralizes interrupted-syscall handling for low-level I/O/event code; study conditional wrappers tied to `HAVE_WAITPID`/`HAVE_WAIT`, and note it resets `errno` before each retry.
