# Research: sources/bpf-next/include/trace/events/power.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/power.h`
Purpose: large umbrella trace header for CPU idle/frequency behavior, device suspend/resume callbacks, wakeup sources, PM QoS, dev PM QoS, platform power domains, and guest halt polling. Important symbols/configuration: shared event classes (`cpu`, `wakeup_source`, `cpu_latency_qos_request`, `pm_qos_update`, `dev_pm_qos_request`) reduce duplication; `pm_verb_symbolic()` maps PM sleep events; sections are gated by `CONFIG_ARM_PSCI_CPUIDLE`, `CONFIG_PM_SLEEP`, and `CONFIG_ARCH_OMAP2PLUS`; `DEFINE_EVENT_PRINT(pm_qos_update, pm_qos_update_flags, ...)` provides an alternate hex-format printer for QoS flags. Dependencies: `linux/cpufreq.h`, `linux/ktime.h`, `linux/pm_qos.h`, `linux/tracepoint.h`, `linux/trace_events.h`, and device/cpufreq structs. Integration role: primary PM trace ABI for many unrelated but power-adjacent subsystems. Risks/study notes: this header exposes a very wide and config-dependent event surface, mixes copied strings with raw `const char *` fields (`suspend_resume`), and its string tokens are likely de facto tooling ABI.
