# Research: sources/bpf-next/include/linux/vtime.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/vtime.h`
Defines virtual CPU time-accounting entry points and wrappers across the native, generic, and disabled accounting configurations. Important symbols are the `vtime_user_*`, `vtime_guest_*`, `vtime_account_*` hooks, `vtime_task_switch()`, `vtime_account_guest_enter/exit()`, and the IRQ/softirq/hardirq accounting helpers that combine vtime and irqtime accounting. Integration is with scheduler/context-tracking paths; study config gating carefully because the same call sites degrade from full accounting to simple `PF_VCPU` flag twiddling when features are off.
