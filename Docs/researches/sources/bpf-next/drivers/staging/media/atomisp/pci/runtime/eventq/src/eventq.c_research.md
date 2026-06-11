# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/eventq/src/eventq.c

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/eventq/src/eventq.c`
- Implements queue-backed event transport using the generic queue API plus the event codec.
- `ia_css_eventq_recv` dequeues a `u32` and decodes it; `ia_css_eventq_send` always encodes four bytes and retries `ia_css_queue_enqueue()` until the queue is no longer full, sleeping via `udelay(1)`.
- Risk note: send is a busy-wait loop with no timeout/cancellation, so a stuck/full queue can stall the caller indefinitely.
