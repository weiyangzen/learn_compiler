# Research: sources/bpf-next/arch/x86/kernel/cpu/proc.c

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/proc.c`
- Purpose: emits x86 CPU data to procfs, primarily `/proc/cpuinfo`, plus per-thread shadow-stack feature lines when configured.
- Important symbols: `show_cpuinfo()`, helpers `show_cpuinfo_core()` / `show_cpuinfo_misc()`, `cpuinfo_op`, `arch_proc_pid_thread_features()`.
- Dependencies/integration: reads `cpuinfo_x86`, feature-name tables (`x86_cap_flags`, `x86_bug_flags`, optional `x86_vmx_flags`), topology masks, `arch_freq_get_on_cpu()`, and `x86_power_flags`.
- Risks/study notes: output shape is highly ABI-like for userspace parsers; optional feature blocks are gated by config and runtime caps; power-management labels come straight from the sparse table, with unknown bits rendered as `[n]`.
