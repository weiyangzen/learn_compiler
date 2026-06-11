# Research: sources/bpf-next/drivers/s390/cio/crw.c

Source group: `group-003156-875e7690b54f`
Grouped report: `Docs/researches/groups/group-003156-875e7690b54f_research.md`

## `sources/bpf-next/drivers/s390/cio/crw.c`
Purpose: central channel-report-word registration and collection thread.

- Important symbols: handler table `crw_handlers[NR_RSCS]`; `crw_register_handler()` / `crw_unregister_handler()`; `crw_collect_info()` kernel thread waits on `crw_nr_req`, repeatedly issues `stcrw()`, handles overflow, and dispatches by reporting source.
- Chaining: supports up to two chained CRWs in normal flow; logs warnings if more appear.
- Dependencies: `stcrw`, machine-check control register bit enablement, kernel thread/wait queue primitives.
- Integration role: feeds CSS, CHSC, and CHP CRW handlers registered elsewhere in this subset.
- Risks: overflow causes blanket callbacks with `overflow=1`; handler dispatch is serialized by `crw_handler_mutex`; repeated signals during wait adjust `crw_nr_req`.
- Study notes: `crw_wait_for_channel_report()` is a synchronous barrier used by higher-level settle logic.
