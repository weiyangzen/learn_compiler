# Research: sources/bpf-next/arch/arm/mach-bcm/board_bcm2835.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-bcm/board_bcm2835.c`
- Purpose and role: machine descriptor for BCM2835/2836/2837 platforms.
- Key symbols/config: compat list varies by `CONFIG_ARCH_MULTI_V6` / `V7`; `.smp = smp_ops(bcm2836_smp_ops)`.
- Dependencies, risks, study notes: BCM2836-style SMP mailbox code is reused even across the broader family list.
