# Research: sources/bpf-next/drivers/dma/idxd/submit.c

Source group: `group-001264-c46a76dfbe29`
Grouped report: `Docs/researches/groups/group-001264-c46a76dfbe29_research.md`

## `sources/bpf-next/drivers/dma/idxd/submit.c`
Purpose: descriptor allocation, freeing, enqueue retrying, submission, and software abort handling for IDXD work queues.

Important symbols/configuration:
- `idxd_alloc_desc()`/`idxd_free_desc()` manage per-WQ descriptor slots via `sbitmap_queue`.
- `idxd_enqcmds()` implements bounded retry for shared-WQ `ENQCMDS`, controlled by `wq->enqcmds_retries`.
- `idxd_submit_desc()` is the core submission path: validates device state, acquires `wq_active`, populates interrupt handle if `IDXD_OP_FLAG_RCI`, adds to `pending_llist`, issues write barrier, and submits via `iosubmit_cmds512` or `idxd_enqcmds`.
- `llist_abort_desc()` and `list_abort_desc()` perform software abort bookkeeping if submission fails after a descriptor was queued for interrupt completion tracking.

Dependencies:
- Uses `idxd.h` structures and helpers, plus register-level submission primitives from architecture-specific code.
- Cooperates tightly with `irq.c` completion processing on `pending_llist`/`work_list`.

Integration role:
- This is the producer side of the IDXD kernel descriptor lifecycle.
- It establishes the invariants the IRQ thread later depends on: descriptors with RCI are visible in `pending_llist` before doorbell/MMIO submission.

Risks:
- Ordering is critical: adding to `pending_llist` before submission is necessary for completion handling, but failed submission then needs precise abort cleanup.
- `wait_for_completion(&wq->wq_resurrect)` in `idxd_submit_desc()` can stall callers during interrupt-handle refresh.
- `idxd_alloc_desc()` blocks with a fixed wait-state choice `ws = &sbq->ws[0]`; scalability behavior depends on `sbitmap_queue` internals.

Study notes:
- The comment on guest-shared SWQs explains why `enqcmds_retries` exists; this file is policy, not just mechanics.
- Read together with `irq_process_pending_llist()` in `irq.c`.
