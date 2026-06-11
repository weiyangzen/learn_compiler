# Research: sources/bpf-next/arch/arm/mach-bcm/bcm63xx_smp.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-bcm/bcm63xx_smp.c`
- Purpose and role: BCM63138 SMP glue around SCU enabling, BootLUT reset-vector setup, and PMB-powered secondary bringup.
- Key symbols/config: `scu_a9_enable()`, `bcm63138_smp_boot_secondary()`, `bcm63138_smp_prepare_cpus()`, and `CPU_METHOD_OF_DECLARE(... "brcm,bcm63138" ...)`.
- Dependencies, risks, study notes: explicitly disables VFP in SMP because CPU1 lacks a usable unit; with `CONFIG_KERNEL_MODE_NEON`, it forces UP. That policy decision is the central behavioral quirk to remember.
