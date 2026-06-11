# Research: sources/bpf-next/include/linux/pm_wakeirq.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/pm_wakeirq.h`
Very small helper interface for binding a dedicated wake IRQ to a device (`dev_pm_set_wake_irq*`, `dev_pm_clear_wake_irq`, managed variant). It is entirely `CONFIG_PM`-gated, with no-op stubs otherwise. Integration-wise this is a narrow contract between PM-capable drivers and wakeup infrastructure; the main study point is that callers must not rely on these stubs to prove wake capability on non-PM builds.
