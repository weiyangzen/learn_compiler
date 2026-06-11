# Research: sources/bpf-next/include/linux/poll.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/poll.h`
Defines the internal polling/select substrate used by file `->poll` operations and select/poll syscalls. Important symbols are `poll_table`, `poll_wait()`, `poll_requested_events()`, `vfs_poll()`, `poll_wqueues`, stack-allocation sizing macros, and protocol conversion helpers `mangle_poll()`/`demangle_poll()`. It integrates filesystem file operations, wait queues, and syscall frontend code; risks are forgetting `poll_wait()` ordering guarantees, assuming `file->f_op->poll` always exists, and mishandling EPOLL/POLL bit translations.
