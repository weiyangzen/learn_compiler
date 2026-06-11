# Research: sources/bpf-next/drivers/soc/apple/rtkit-internal.h

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/apple/rtkit-internal.h`
- Purpose: private RTKit internal definitions shared across `rtkit.c` and `rtkit-crashlog.c`.
- Important symbols: `struct apple_rtkit` with mailbox handle, completions, power state, crash state, endpoint bitmap, shared-memory buffers, and ordered workqueue.
- Dependencies/config: public `linux/soc/apple/rtkit.h`, DMA APIs, workqueues, mailbox interface.
- Integration role: central private state model for the RTKit library.
- Risks/study notes: the include guard name has a typo (`INTERAL`), but it is self-consistent within this header.
