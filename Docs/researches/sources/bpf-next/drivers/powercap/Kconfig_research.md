# Research: sources/bpf-next/drivers/powercap/Kconfig

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/powercap/Kconfig`
- Purpose/integration: configuration entry point for the generic powercap subsystem and its in-tree clients: Intel RAPL (MSR/TPMI), idle injection, ARM SCMI powercap, and DTPM with optional CPU/devfreq backends.
- Key points/risks: `POWERCAP` gates the submenu; `INTEL_RAPL_CORE` is hidden and selected by frontends, `IDLE_INJECT` depends on `CPU_IDLE`, `ARM_SCMI_POWERCAP` on `ARM_SCMI_PROTOCOL`, and `DTPM*` depends on OF plus energy-model/SMP where relevant. No defaults beyond `IDLE_INJECT default n`.
