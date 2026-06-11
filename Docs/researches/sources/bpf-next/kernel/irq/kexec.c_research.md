# Research: sources/bpf-next/kernel/irq/kexec.c

Source group: `group-003916-e4b4293ff535`
Grouped report: `Docs/researches/groups/group-003916-e4b4293ff535_research.md`

## `sources/bpf-next/kernel/irq/kexec.c`
- Purpose: masks/shuts down started interrupts during kexec transition so the new kernel does not inherit active or forwarded interrupt state.
- Important symbols: single exported routine `machine_kexec_mask_interrupts()`; per-descriptor loop via `for_each_irq_desc`; optional active-state clearing with `irq_set_irqchip_state(..., IRQCHIP_STATE_ACTIVE, false)`.
- Configuration pivot: `CONFIG_GENERIC_IRQ_KEXEC_CLEAR_VM_FORWARD` adds logic to clear “forwarded to VM” active state before falling back to EOI.
- Dependencies: irq descriptors, irq chips, `irqd_is_started()`, `irqd_irq_inprogress()`, chip `irq_eoi`, and `irq_shutdown()`.
- Integration role: late shutdown/switch-over support for architectures using generic IRQ infrastructure during kexec.
- Risks: relies on chip callbacks being safe in this late context; only started IRQs are processed; forwarded-interrupt cleanup is best-effort and falls back to EOI semantics.
- Study notes: this is a narrow teardown hook; compare with normal suspend/shutdown paths in `pm.c` and `manage.c` to understand differences.
