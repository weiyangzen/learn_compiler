# Research: sources/bpf-next/arch/arm/mach-dove/mpp.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-dove/mpp.c`
- Purpose and role: configures multi-purpose pins/groups for Dove beyond the base Orion MPP block.
- Key symbols/config: `dove_mpp_conf()`, group descriptors, GPIO validity setup, AU1/NFC special-group configuration, and debug register dumps.
- Dependencies, risks, study notes: depends on `plat/orion-gpio` and direct writes to several Dove-specific control registers. The AU1 group is notably nonuniform and encoded across multiple registers, which is easy to misread.
