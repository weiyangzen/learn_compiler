# Research: sources/bpf-next/arch/arm/common/bL_switcher.c

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/common/bL_switcher.c`
Purpose: Core runtime for ARM big.LITTLE cluster switching using MCPM, including per-CPU switch threads, activation control, sysfs, tracepoints, and logical/physical CPU remapping.

Important symbols/configuration: `bL_switch_to()` performs the critical switch flow; `bL_do_switch()` and `bL_switchpoint()` handle the stack-isolated suspend/resume handoff; `bL_switch_request_cb()` is the public async API; activation is managed by `bL_switcher_enable()/disable()`, notifier chain `bL_activation_notifier`, and sysfs attributes `active` and `trace_trigger`. Data structures include `bL_thread`, `bL_switcher_cpu_pairing[]`, `bL_gic_id[][]`, and masks of removed logical CPUs.

Dependencies/integration: Deeply coupled to MCPM (`mcpm_*`), GIC (`gic_*`), CPU PM, CPU hotplug states, tracepoints in `power_cpu_migrate.h`, and the `asm/bL_switcher.h` API. It registers late via `late_initcall()` and can auto-enable unless `no_bL_switcher` core param is set.

Risks/study notes: This is highly concurrency- and hardware-sensitive code: it disables IRQ/FIQ in the critical window, rewrites `cpu_logical_map()`, relies on cross-CPU handshakes and stack isolation, and assumes dual-cluster topology. `bL_switcher_get_enabled()` locks but does not unlock; callers must pair with `bL_switcher_put_enabled()`. Study the CPU pairing/offlining logic carefully, since incorrect assumptions there break hotplug and scheduler-visible topology.
