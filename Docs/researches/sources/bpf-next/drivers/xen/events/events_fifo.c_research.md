# Research: sources/bpf-next/drivers/xen/events/events_fifo.c

Source group: `group-003519-4a06e1c11b58`
Grouped report: `Docs/researches/groups/group-003519-4a06e1c11b58_research.md`

## `sources/bpf-next/drivers/xen/events/events_fifo.c`
Purpose: FIFO-based Xen event-channel ABI backend. It implements the `evtchn_ops` methods used by `events_base.c` for setup, masking, pending-bit manipulation, event queue consumption, resume, and per-CPU init/deinit.

Important symbols/configuration:
- `event_array[]` stores per-port `event_word_t` state pages; `event_array_pages` tracks currently expanded pages.
- Per-CPU `cpu_control_block` and `cpu_queue.head[]` mirror Xen FIFO queue control structures.
- Bit helpers `BM()` / `EVTCHN_FIFO_BIT()` handle alignment differences on 64-bit vs 32-bit hosts.
- `evtchn_fifo_setup()` grows the shared event array lazily via `EVTCHNOP_expand_array`.

Dependencies:
- Xen FIFO ABI constants/types from `event_channel.h` and `struct evtchn_fifo_control_block`.
- Hypercalls `EVTCHNOP_init_control`, `EVTCHNOP_expand_array`, `EVTCHNOP_unmask`.
- Calls back into common dispatch via `handle_irq_for_port()`.

Integration role:
- Selected at boot by `xen_init_IRQ()` when `xen_fifo_events` remains enabled.
- Supplies queue draining through `evtchn_fifo_handle_events()`, which is what the generic upcall loop invokes through `evtchn_ops->handle_events`.

Risks:
- Pending/masked/busy/link bits are updated locklessly with cmpxchg; ordering bugs would corrupt queue state.
- `evtchn_fifo_unmask()` requires interrupts disabled and falls back to a hypercall if the port is pending.
- Resume resets `event_array_pages` but reuses old pages; correctness depends on later re-expansion during rebinding.

Study notes:
- Read `consume_one_event()` and `__evtchn_fifo_handle_events()` first; that is the actual dequeue path.
- Compare `clear_masked_cond()` with the ABI comment: it intentionally preserves pending events while clearing `MASKED`.
- `bind_to_cpu` is a no-op here, so CPU targeting is effectively managed by Xen control blocks, not backend-local software state.
