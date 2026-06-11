# Research: sources/bpf-next/arch/arm/mach-at91/sam_secure.h

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-at91/sam_secure.h`
- Purpose and role: declarations/constants for secure monitor interaction.
- Key symbols/config: SMC IDs `SAMA5_SMC_SIP_SET_SUSPEND_MODE` and `...GET_SUSPEND_MODE`, plus exported helpers.
- Dependencies, risks, study notes: consumed by `pm.c` and `sama5.c`; the SMC ID values are firmware ABI.
