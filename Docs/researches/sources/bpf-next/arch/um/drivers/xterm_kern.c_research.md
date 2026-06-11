# Research: sources/bpf-next/arch/um/drivers/xterm_kern.c

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/drivers/xterm_kern.c`
- Purpose: kernel-side wait/IRQ path that receives a passed FD and helper PID from the xterm helper over a Unix socket.
- Important symbols: `struct xterm_wait`, `xterm_interrupt()`, `xterm_fd()`.
- Dependencies/integration: relies on `os_rcv_fd_msg()`, UML IRQ registration on `XTERM_IRQ`, and completion-based synchronization.
- Risks/study notes: `xterm_fd()` blocks indefinitely waiting for completion; the in-code comment explicitly notes that xterm launch failures can hang this path.
