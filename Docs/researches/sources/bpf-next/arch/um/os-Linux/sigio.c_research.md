# Research: sources/bpf-next/arch/um/os-Linux/sigio.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/os-Linux/sigio.c`
Purpose: host SIGIO support, including a fallback thread-based workaround when pty output SIGIO is broken. Important symbols: `add_sigio_fd()/ignore_sigio_fd()`, `sigio_broken()`, `maybe_sigio_broken()`, SIGIO self-test helpers, `write_sigio_thread()`, `sigio_cleanup()`. Dependencies: epoll, helper threads, pty/openpty testing, `raw()`, and kernel-side `sigio_lock()`. Integration role: underpins asynchronous fd wakeups that feed UML IRQ/signal delivery. Risks/study notes: the workaround spins a dedicated helper thread that `tgkill`s SIGIO on readiness; startup-time SIGIO testing is platform-dependent and can silently switch behavior.
