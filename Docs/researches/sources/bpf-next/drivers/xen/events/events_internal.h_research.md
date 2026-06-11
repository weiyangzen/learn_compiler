# Research: sources/bpf-next/drivers/xen/events/events_internal.h

Source group: `group-003519-4a06e1c11b58`
Grouped report: `Docs/researches/groups/group-003519-4a06e1c11b58_research.md`

## `sources/bpf-next/drivers/xen/events/events_internal.h`
Purpose: internal abstraction layer between generic event-channel/IRQ logic and the specific event ABI implementation.

Important symbols/configuration:
- `struct evtchn_ops` defines the backend contract: channel limits, per-port setup/remove/bind, pending/mask ops, event consumption, resume, and per-CPU lifecycle hooks.
- Inline wrappers (`xen_evtchn_port_setup`, `mask_evtchn`, `xen_evtchn_handle_events`, etc.) hide backend selection behind `evtchn_ops`.
- Declares `xen_evtchn_2l_init()` and `xen_evtchn_fifo_init()` bootstrap entry points.

Dependencies:
- Depends on Xen event channel types and the shared `struct evtchn_loop_ctrl` defined in the base implementation.
- Global `evtchn_ops` is provided by `events_base.c` and set by backend init.

Integration role:
- This header is the seam that lets `events_base.c` stay ABI-agnostic.
- Any new event ABI must satisfy this interface.

Risks:
- `remove` and `resume` are optional hooks, so callers must tolerate NULL behavior.
- Because wrappers are thin, semantic mismatches between backends are not normalized here.

Study notes:
- The header is small but central; it explains exactly what `events_base.c` expects from FIFO/2-level implementations.
- Useful checklist when tracing any event-channel operation: generic code always eventually lands in one of these hooks.
