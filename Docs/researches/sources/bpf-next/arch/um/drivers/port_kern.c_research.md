# Research: sources/bpf-next/arch/um/drivers/port_kern.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/port_kern.c`
Purpose: kernel-side connection broker for `port:` channels. It listens on TCP ports, spawns telnet helpers, queues accepted connections, and hands them to waiting UML lines.

Important symbols/configuration: `struct port_list`, `port_dev`, `connection`; `port_interrupt()` schedules accept work; `port_accept()` calls `port_connection()`, installs an IRQ on the helper pipe, and either queues the connection or sends the `NO_WAITER_MSG`; `port_wait()` blocks until a completed connection is available.

Dependencies/integration: uses `um_request_irq`, `os_rcv_fd_msg`, `port_user.c` accept/listen helpers, and is wrapped by the `port` channel backend.

Risks/study notes: `pipe_interrupt()` moves a connection to `connections` list without taking `port->lock`, but `port_wait()` removes from that list under the lock; list synchronization deserves scrutiny. The accept side uses workqueue + IRQ + completion indirection, so teardown order matters.
