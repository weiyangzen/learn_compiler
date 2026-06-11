# Research: sources/bpf-next/arch/arm/mach-davinci/irqs.h

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-davinci/irqs.h`
- Purpose and role: interrupt numbering for DA8xx/DA850.
- Key symbols/config: `IRQ_DA8XX_*` and `IRQ_DA850_*`, plus `DA850_N_CP_INTC_IRQ`.
- Dependencies, risks, study notes: driver/platform-device resources in this subset reference these symbolic IRQs directly.
