# Research: sources/bpf-next/drivers/misc/mei/interrupt.c

Source group: `group-002307-5e9e799bdfa9`
Grouped report: `Docs/researches/groups/group-002307-5e9e799bdfa9_research.md`

## `sources/bpf-next/drivers/misc/mei/interrupt.c`
Purpose: generic interrupt-bottom-half logic for parsing inbound MEI messages, dispatching HBM/client payloads, advancing queued writes, and handling stall/connect timers.

Important symbols/configuration:
- Read path: `mei_irq_read_handler()`, `mei_cl_irq_read_msg()`, `mei_irq_discard_msg()`.
- Write path: `mei_irq_write_handler()`, `mei_cl_irq_read()`, `mei_cl_irq_disconnect_rsp()`.
- Completion path: `mei_irq_compl_handler()`.
- Timer path: `mei_schedule_stall_timer()`, `mei_timer()`, `mei_connect_timeout()`.

Dependencies:
- Works atop transport-provided primitives like `mei_read_hdr()`, `mei_read_slots()`, `mei_hbuf_empty_slots()`.
- Uses HBM dispatch from `hbm.c` and client queue helpers from `client.h`.

Integration role:
- Shared logic used by both `hw-me.c` and `hw-txe.c` thread handlers after transport-specific IRQ acknowledgement.

Risks:
- Header parsing is delicate: extended headers and DMA-ring length adjustments depend on correct slot arithmetic.
- Unknown extended header types set callback status to protocol error and still complete/discard.
- `mei_timer()` can call `mei_reset()` directly under device lock on stalled init or connect timeout.

Study notes:
- `hdr_is_hbm()`/`hdr_is_fixed()` explain message routing rules.
- `mei_irq_write_handler()` shows the prioritization order: complete waiting writes, then control writes, then normal writes.
