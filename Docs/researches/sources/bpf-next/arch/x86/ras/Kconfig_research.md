# Research: sources/bpf-next/arch/x86/ras/Kconfig

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/ras/Kconfig`
Defines the `RAS_CEC` correctable-error collector and optional `RAS_CEC_DEBUG`, with hard dependencies on x86 MCE, memory failure, and debugfs. Integration role is policy/config only; the help text makes clear the feature is only meaningful on ECC-capable hardware with DRAM ECC enabled.
