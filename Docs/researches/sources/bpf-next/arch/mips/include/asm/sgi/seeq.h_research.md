# Research: sources/bpf-next/arch/mips/include/asm/sgi/seeq.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/sgi/seeq.h`
- Purpose: SGI SEEQ Ethernet platform-data definition.
- Key symbols: `struct sgiseeq_platform_data` with `hpc`, `irq`, and `mac`.
- Dependencies/integration/risk: bridges SGI platform discovery to a SEEQ Ethernet driver; depends on `hpc3.h` and Ethernet MAC length constants. No local logic.
