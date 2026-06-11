# Research: sources/bpf-next/drivers/accel/habanalabs/common/irq.c

Source group: `group-000980-96df33fb4ebc`
Grouped report: `Docs/researches/groups/group-000980-96df33fb4ebc_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/irq.c`
- Purpose: completion queue, event queue, and user interrupt handling; also CQ/EQ allocation/reset helpers.
- Important symbols/config: pointer helpers `hl_cq_inc_ptr`, `hl_eq_inc_ptr`; CQ handler `hl_irq_handler_cq`; EQ handler `hl_irq_handler_eq`; user interrupt handlers and timestamp-wait processing; queue init/reset helpers `hl_cq_init/reset`, `hl_eq_init/reset`.
- Dependencies: workqueues (`cq_wq`, `cs_cmplt_wq`, `eq_wq`, `ts_free_obj_wq`), shadow CS/job arrays, user interrupt lists, ASIC callbacks (`handle_eqe`, `update_eq_ci`), and reset logic via `hl_device_cond_reset`.
- Integration role: CQ interrupts convert hardware completion entries into queued job/CS finish work and release CQ slots. EQ interrupts copy EQEs into work items for deferred ASIC-specific processing. User interrupts wake waiters or stamp timestamp buffers.
- Risks: `hl_irq_handler_eq()` drops back to clearing/advancing the EQ entry even if `kmalloc_obj(..., GFP_ATOMIC)` fails, so EQ events can be lost under memory pressure. Timestamp registration cleanup mixes fixed pools and dynamic fallback allocations in IRQ context, which is correct but complex.
- Study notes: pair this with `hw_queue.c`; the shadow queue/shadow CS indices written during submission are what IRQ-side code consumes to find software objects to complete.
