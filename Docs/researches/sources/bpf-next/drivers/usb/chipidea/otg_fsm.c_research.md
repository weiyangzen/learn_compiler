# Research: sources/bpf-next/drivers/usb/chipidea/otg_fsm.c

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/chipidea/otg_fsm.c`
- Purpose: full OTG 2.0 finite-state-machine support for HNP/SRP, timer management, sysfs inputs, OTG IRQ interpretation, and role transitions between host and gadget.
- Important symbols: sysfs attrs `a_bus_req`, `a_bus_drop`, `b_bus_req`, `a_clr_err`; timer arrays/handlers; `ci_otg_add_timer()/del_timer()`, `ci_otg_hrtimer_func()`, `ci_otg_ops`, `ci_otg_fsm_work()`, `ci_otg_fsm_irq()`, `ci_hdrc_otg_fsm_init()/start()/remove()`.
- Dependencies/integration: builds on Linux `otg-fsm` core, ChipIdea OTGSC helpers, generic role start/stop paths, regulator/PHY/VBUS controls, and the OTG workqueue from `otg.c`.
- Risks/study notes: timer scheduling is subtle; `ci_otg_del_timer()` appears to choose the next timer using `ktime_before(next, cur)` rather than picking the earliest timeout, which is worth close review. The file also exposes manual FSM inputs via sysfs, which directly influence live role transitions.
