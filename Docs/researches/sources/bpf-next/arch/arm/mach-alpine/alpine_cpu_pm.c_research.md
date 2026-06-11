# Research: sources/bpf-next/arch/arm/mach-alpine/alpine_cpu_pm.c

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/mach-alpine/alpine_cpu_pm.c`
Provides low-level CPU wakeup support by programming a resume-address mailbox and clearing a sysfabric power-control register. `alpine_cpu_pm_init()` locates the syscon regmap and `alpine-cpu-resume` MMIO area, validates a watermark against `AL_CPU_RESUME_MAGIC_NUM`, and gates `alpine_cpu_wakeup()` on `wakeup_supported`. Integration role is shared by Alpine SMP bring-up; risks are the 32-bit resume-address truncation contract and dependence on firmware honoring the mailbox semantics.
