# Research: sources/bpf-next/arch/arm/mach-alpine/alpine_cpu_resume.h

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/mach-alpine/alpine_cpu_resume.h`
Defines the firmware-shared CPU resume mailbox layout (`struct al_cpu_resume_regs{,_per_cpu}`) and watermark constants. This is ABI-relevant between kernel and boot/secure firmware, so field order and widths matter.
