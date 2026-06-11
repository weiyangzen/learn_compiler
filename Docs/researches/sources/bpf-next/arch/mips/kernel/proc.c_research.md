# Research: sources/bpf-next/arch/mips/kernel/proc.c

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/proc.c`
Purpose: Implements `/proc/cpuinfo` output for MIPS and a notifier chain for platform-specific extensions.

Important symbols/configuration: `show_cpuinfo`, `cpuinfo_op`, `register_proc_cpuinfo_notifier`, `proc_cpuinfo_notifier_call_chain`, globals `vced_count/vcei_count`.

Dependencies/integration: Reads from `cpu_data[]`, many `cpu_has_*` feature flags, SMP online state, machine name/system type hooks, and raw notifier chain callbacks.

Risks: Output is feature-flag dense and manually formatted; notifier callbacks can append platform data without locking beyond boot-time assumptions. Formatting paths with dynamic `sprintf`/`seq_printf` are easy to disturb.

Study notes: Good map of exposed CPU capability bits and how `cpu_data` fields surface to user space.
