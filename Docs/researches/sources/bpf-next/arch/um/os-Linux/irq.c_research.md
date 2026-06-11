# Research: sources/bpf-next/arch/um/os-Linux/irq.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/os-Linux/irq.c`
Purpose: host epoll backend for UML irq/user-fd event monitoring. Important symbols: `os_setup_epoll()`, `os_waiting_for_events_epoll()`, `os_add/mod/del_epoll_fd()`, `os_event_mask()`, `os_epoll_get_data_pointer()`, `os_set_ioignore()`. Dependencies: host `epoll_*` APIs and UML irq type enum. Integration role: lets UML multiplex host fd readiness into guest IRQ handling. Risks/study notes: `os_add_epoll_fd()` uses `EPOLLET` but `os_mod_epoll_fd()` does not re-add it explicitly; edge-trigger assumptions live in callers.
