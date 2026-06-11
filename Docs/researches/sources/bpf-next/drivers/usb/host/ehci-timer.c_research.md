# Research: sources/bpf-next/drivers/usb/host/ehci-timer.c

Source group: `group-003432-bf1bc67d02f5`
Grouped report: `Docs/researches/groups/group-003432-bf1bc67d02f5_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-timer.c`
- Purpose/key symbols: Central hrtimer event engine for EHCI, using `enabled_hrtimer_events`, per-event deadlines, and `next_hrtimer_event` to multiplex polling and deferred work. Handlers cover schedule state polling (`ehci_poll_ASS/PSS`), controller death cleanup, delayed QH unlink progression, iTD/siTD freeing, lost-IAA recovery, deferred schedule disable, and the I/O watchdog.
- Dependencies/integration/risks: Tightly coupled to async/periodic scheduler state in `ehci-q.c` and `ehci-sched.c`, register command/status bits, and `ehci_work()`. Study note: this file explains many “why is work deferred?” behaviors; risk lies in subtle delayed-event races, but the code explicitly resets/re-enables events under the EHCI lock.
