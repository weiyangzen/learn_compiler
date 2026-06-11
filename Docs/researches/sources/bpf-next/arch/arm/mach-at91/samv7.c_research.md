# Research: sources/bpf-next/arch/arm/mach-at91/samv7.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-at91/samv7.c`
- Purpose and role: DT machine descriptor for SAMV7.
- Key symbols/config: `samv7_dt_board_compat`; no late PM hook.
- Dependencies, risks, study notes: this platform is just matched and bootstrapped; none of the AT91 PM machinery here is wired in.
