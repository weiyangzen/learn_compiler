# Research: sources/bpf-next/arch/um/os-Linux/tty.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/os-Linux/tty.c`
Purpose: host pty acquisition helper. Important symbols: `get_pty()`, `grantpt_cb()`, `struct grantpt_info`. Dependencies: `/dev/ptmx`, `grantpt()`, `unlockpt()`, and `initial_thread_cb()` because `grantpt()` must run on the initial thread. Integration role: provides pseudoterminals for UML consoles and related host I/O plumbing. Risks/study notes: the initial-thread callback requirement is easy to miss and reflects host libc/tty constraints rather than guest logic.
