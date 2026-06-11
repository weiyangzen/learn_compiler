# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp_kms.c

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp_kms.c`
- Purpose: generic MDP IRQ registration/dispatch helpers shared by MDP variants.
- Important symbols: `update_irq()` recomputes aggregate mask from vblank users plus internal handlers; `mdp_dispatch_irqs()` walks handler list and invokes callbacks outside the spinlock; `mdp_update_vblank_mask()` toggles user-facing vblank bits; `mdp_irq_wait()` implements a temporary waiter using a waitqueue; `mdp_irq_register/unregister()` maintain the handler list.
- Dependencies: `struct mdp_kms`, spinlocks, linked lists, wait queues, variant-specific `set_irqmask()` callback.
- Integration role: small framework under the variant driver (`mdp5_set_irqmask()` et al.) for both vblank and transient housekeeping interrupts.
- Risks: the wait queue is global (`static DECLARE_WAIT_QUEUE_HEAD(wait_event)`), so all instances share it; handler callbacks run unlocked, so they must tolerate concurrent list changes and hardware state changes.
- Study notes: `mdp_kms->in_irq` suppresses immediate mask recomputation during dispatch and defers it to the end of the IRQ walk.
