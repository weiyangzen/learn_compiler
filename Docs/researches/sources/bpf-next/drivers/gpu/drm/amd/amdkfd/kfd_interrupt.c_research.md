# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_interrupt.c

Source group: `group-001371-2afa3426d688`
Grouped report: `Docs/researches/groups/group-001371-2afa3426d688_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_interrupt.c`
- Purpose: common interrupt buffering/workqueue layer for KFD. It decouples ISR-time filtering from slower processing.
- Important symbols: `KFD_IH_NUM_ENTRIES`, `kfd_interrupt_init/exit`, `enqueue_ih_ring_entry`, `interrupt_wq`, `interrupt_is_wanted`.
- Dependencies: uses per-node `ih_fifo`, per-device `event_interrupt_class`, kernel `kfifo`, workqueues, and memory barriers.
- Integration role: every ASIC-specific `event_interrupt_class` plugs into this file; ISR-side code asks `interrupt_is_wanted`, queues entries, then `interrupt_wq` drains them through the generation-specific `interrupt_wq` callback.
- Risks: fixed FIFO with no back-pressure can drop interrupts under load; code assumes single reader/writer and non-reentrancy around FIFO helpers.
- Study notes: `interrupt_is_wanted` intentionally avoids boolean short-circuiting so all client ISR hooks could contribute if the design ever expands beyond one class.
