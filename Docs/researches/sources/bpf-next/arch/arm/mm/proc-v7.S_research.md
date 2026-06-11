# Research: sources/bpf-next/arch/arm/mm/proc-v7.S

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/mm/proc-v7.S`
Purpose: ARMv7 processor backend in assembly for MMU/cache/TLB setup, reset, suspend/resume, and per-core proc-info registration. Important symbols: `cpu_v7_*` entry points, `__v7_setup*`, errata handlers (`__ca8_errata`, `__ca9_errata`, etc.), `define_processor_functions`, and `__v7_proc` proc-info macro; behavior is heavily gated by `CONFIG_ARM_LPAE`, `CONFIG_SMP`, `CONFIG_HARDEN_BRANCH_PREDICTOR`, `CONFIG_ARM_CPU_SUSPEND`, and core-specific errata configs. Dependencies/integration: includes `proc-v7-2level.S` or `proc-v7-3level.S`, relies on `proc-macros.S`, cp15 register conventions, and exports proc descriptors consumed by ARM CPU detection. Risks/study notes: very configuration-dense; subtle branch-predictor hardening aliases and suspend register save sets differ by core, so ABI/call-site assumptions around `switch_mm`, `set_pte_ext`, and resume paths are easy to break.
