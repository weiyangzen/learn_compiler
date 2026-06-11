# Research: sources/bpf-next/drivers/usb/host/ohci-q.c

Source group: `group-003435-0f437c124afd`
Grouped report: `Docs/researches/groups/group-003435-0f437c124afd_research.md`

## `sources/bpf-next/drivers/usb/host/ohci-q.c`
- Core software scheduler/completion engine for endpoint descriptors (EDs), transfer descriptors (TDs), URB submission, done-list processing, and unlink cleanup.
- Important symbols/config: `urb_free_priv()`, `finish_urb()`, `balance()`, `periodic_link()/unlink()`, `ed_schedule()/deschedule()/get()/start_ed_unlink()`, `td_fill()`, `td_submit_urb()`, `td_done()`, `ed_halted()`, `update_done_list()`, `finish_unlinks()`, `takeback_td()`, `process_done_list()`, `ohci_work()`.
- Dependencies/integration: depends on `ohci.h` types and memory allocators from `ohci-mem.c`; called from enqueue/dequeue, IRQ, hub suspend paths, and watchdog logic. Risks/study notes: this is the hardest correctness surface: list shadowing vs hardware pointers, toggle preservation, unlink races, periodic bandwidth accounting, and single-threaded `ohci_work()` restart logic.
