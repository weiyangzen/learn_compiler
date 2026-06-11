# Research: sources/bpf-next/drivers/base/power/wakeirq.c

Source group: `group-001056-068960ad4726`
Grouped report: `Docs/researches/groups/group-001056-068960ad4726_research.md`

## `sources/bpf-next/drivers/base/power/wakeirq.c`
- Purpose: helper layer for associating device IRQs with PM wake functionality, including dedicated wake IRQs and runtime-PM-managed enable/disable sequencing.
- Important symbols: attachment/cleanup `dev_pm_set_wake_irq()`, `dev_pm_clear_wake_irq()`, `devm_pm_set_wake_irq()`; dedicated wake IRQ setup `dev_pm_set_dedicated_wake_irq()` and `_reverse()`; threaded handler `handle_threaded_wake_irq()`; runtime PM sequencing hooks `dev_pm_enable_wake_irq_check()`, `dev_pm_disable_wake_irq_check()`, `dev_pm_enable_wake_irq_complete()`; system sleep arm/disarm `dev_pm_arm_wake_irq()`, `dev_pm_disarm_wake_irq()`.
- Dependencies: IRQ core, runtime PM resume path, wakeup-source attachment hooks in `wakeup.c`, `struct wake_irq` status bits from `pm_wakeirq.h`.
- Integration role: runtime PM and system-sleep code call into these helpers to lazily manage wake IRQ enablement around suspend/resume, while drivers consume the public setup APIs during probe/remove.
- Risks: correctness depends on `wirq->status` bit transitions staying consistent with runtime PM state; dedicated reverse ordering exists because some hardware must enable wake IRQ after `runtime_suspend`; threaded handler assumes runtime resume is the right reaction when IRQ is not already flagged as wakeup.
- Study notes: generic attached wake IRQ and dedicated allocated wake IRQ are distinct modes; dedicated IRQs start with `IRQF_NO_AUTOEN` and may be enabled either before or after device suspend callback.
