# Research: sources/bpf-next/kernel/power/qos.c

Source group: `group-003924-ccb306337d43`
Grouped report: `Docs/researches/groups/group-003924-ccb306337d43_research.md`

## `sources/bpf-next/kernel/power/qos.c`
- Purpose: implementation of PM QoS aggregation and public APIs for latency/frequency constraints, including userspace misc devices for CPU latency constraints.
- Important symbols: `pm_qos_update_target()`, `pm_qos_update_flags()`, `cpu_latency_qos_*`, `cpu_wakeup_latency_qos_*`, `freq_constraints_init()`, `freq_qos_add/update/remove_request()`, notifier registration helpers.
- Dependencies: global `pm_qos_lock`, plist-based priority aggregation, blocking notifiers, miscdevice/file operations, tracepoints, and CPU idle wakeup hooks.
- Integration role: provides system-wide and subsystem-facing constraint propagation. CPU latency requests can wake idle CPUs when the effective target tightens; frequency QoS exposes a reusable constraint container for other subsystems.
- Configuration and interfaces: CPU-latency misc device `cpu_dma_latency`; optional `cpu_wakeup_latency`; CPU-latency code is gated by `CONFIG_CPU_IDLE`, wakeup-latency device by `CONFIG_PM_QOS_CPU_SYSTEM_WAKEUP`.
- Risks and study notes: constraint type semantics matter (`PM_QOS_MIN` vs `PM_QOS_MAX` invert aggregation direction); request objects must not be reused incorrectly because active-state checks are shallow; flags QoS recomputes ORed state by linear scan on removal.
