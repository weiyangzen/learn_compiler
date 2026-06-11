# Research: sources/bpf-next/include/linux/pm_qos.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/pm_qos.h`
Provides PM QoS and frequency QoS data structures and APIs for latency/frequency constraints at CPU and device scope. Important objects are `pm_qos_constraints`, `dev_pm_qos`, `freq_constraints`, and request wrappers (`pm_qos_request`, `dev_pm_qos_request`, `freq_qos_request`); values are intentionally 32-bit for lockless atomic reads, and `CONFIG_PM`, `CONFIG_CPU_IDLE`, and `CONFIG_PM_QOS_CPU_SYSTEM_WAKEUP` select real implementations versus trivial defaults. This integrates power management with scheduler/idle paths and device policy by aggregating min/max constraints and flags; risks are misreading default/no-constraint semantics, using the wrong request type, or assuming inline stubs imply meaningful QoS enforcement when PM is disabled.
