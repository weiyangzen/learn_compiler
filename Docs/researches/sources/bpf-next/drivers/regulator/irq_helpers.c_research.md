# Research: sources/bpf-next/drivers/regulator/irq_helpers.c

Source group: `group-003125-7b0f05bc91fd`
Grouped report: `Docs/researches/groups/group-003125-7b0f05bc91fd_research.md`

## `sources/bpf-next/drivers/regulator/irq_helpers.c`
Generic IRQ-to-regulator-event bridge for drivers that need notifier delivery, error caching, delayed re-enable, and last-resort shutdown behavior. Important symbols are `struct regulator_irq`, threaded handler `regulator_notifier_isr()`, retry/recovery worker `regulator_notifier_isr_work()`, public registration/cancel helpers, and the trivial mapper `regulator_irq_map_event_simple()`. It depends on regulator-core internals (`cached_err`, `err_lock`, notifier chain, `regulator_irq_desc` callbacks) plus workqueues and IRQ APIs, and integrates as reusable infrastructure for PMIC drivers with fault IRQs. Risks: `regulator_irq_helper_cancel()` nulls only a local copy instead of `*handle`, some paths rely on driver callbacks to fully initialize `states[]`, and error handling is subtle because retry counts, delayed work, and shutdown escalation are split across ISR and worker.
