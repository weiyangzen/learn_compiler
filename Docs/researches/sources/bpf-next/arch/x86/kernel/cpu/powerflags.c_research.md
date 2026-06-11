# Research: sources/bpf-next/arch/x86/kernel/cpu/powerflags.c

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/powerflags.c`
- Purpose: string table for `/proc/cpuinfo` power-management capability names.
- Important symbols: `x86_power_flags[32]`; only early entries are initialized, others default to `NULL`.
- Dependencies/integration: consumed by `proc.c` when formatting the `power management:` line from `cpuinfo_x86.x86_power`.
- Risks/study notes: one slot is intentionally `""` so output formatting skips a label; adding/removing flags must stay aligned with CPUID bit definitions elsewhere.
