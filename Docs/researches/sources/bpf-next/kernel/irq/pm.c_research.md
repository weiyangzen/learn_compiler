# Research: sources/bpf-next/kernel/irq/pm.c

Source group: `group-003916-e4b4293ff535`
Grouped report: `Docs/researches/groups/group-003916-e4b4293ff535_research.md`

## `sources/bpf-next/kernel/irq/pm.c`
- Purpose: IRQ-specific suspend/resume handling, including wakeup-armed interrupts, early resume, and per-action suspend semantics.
- Important symbols: `irq_pm_handle_wakeup()`, accounting hooks `irq_pm_install_action()` / `_remove_action()`, suspend/resume core `suspend_device_irqs()`, `resume_device_irqs()`, `rearm_wake_irq()`.
- Dependencies: irq descriptor state bits (`IRQS_SUSPENDED`, `IRQS_PENDING`), wakeup flags on `irq_data`, chip flags such as `IRQCHIP_ENABLE_WAKEUP_ON_SUSPEND` and `IRQCHIP_MASK_ON_SUSPEND`, PM core wakeup notifier `pm_system_irq_wakeup()`, syscore registration.
- Integration role: ties genirq state into system suspend/resume ordering and per-handler flags like `IRQF_NO_SUSPEND`, `IRQF_COND_SUSPEND`, `IRQF_FORCE_RESUME`, `IRQF_EARLY_RESUME`.
- Risks: depth manipulation during suspend/resume is nontrivial; wakeup-enabled disabled IRQs may be temporarily enabled on suspend; correctness depends on action-depth counters staying consistent with request/free paths in `manage.c`.
- Study notes: follow `suspend_device_irq()` and `resume_irq()` together; most semantics come from combining descriptor state bits with action counters.
