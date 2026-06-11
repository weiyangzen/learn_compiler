# Research: sources/bpf-next/arch/x86/realmode/rm/bioscall.S

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/realmode/rm/bioscall.S`
Purpose: thin wrapper that reuses `arch/x86/boot/bioscall.S` inside the realmode build. Dependencies/integration: inherits BIOS interrupt helpers used by wakeup/video code without duplicating source. Risks/study notes: behavior is defined entirely by the included boot implementation; any changes there affect both boot and realmode consumers.
