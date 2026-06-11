# Research: sources/bpf-next/arch/arm/mach-davinci/psc.h

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-davinci/psc.h`
- Purpose and role: PSC domain/module IDs, register offsets, and state bit definitions.
- Key symbols/config: `DA8XX_LPSC*`, `PTCMD/PTSTAT/MDSTAT/MDCTL`, and PSC state constants.
- Dependencies, risks, study notes: consumed by suspend assembly and likely other power code outside this subset. These constants encode hardware control-state machine semantics.
