# Research: sources/bpf-next/drivers/cpuidle/cpuidle-haltpoll.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpuidle/cpuidle-haltpoll.c`
Purpose: cpuidle driver paired with the haltpoll governor for KVM guests, allowing bounded polling before architectural idle. Important symbols: module param `force`, per-CPU device allocation, `default_enter_idle()`, `haltpoll_driver`, CPU hotplug callbacks, and `haltpoll_want()` using `KVM_HINTS_REALTIME`. Integration/risk: only loads when no `idle=` override is present and paravirt/KVM hints allow it; device lifetime is driven by cpuhp and `arch_haltpoll_enable/disable()`. Study note: this file is more about scheduler/guest latency tradeoffs than deep hardware idle states.
