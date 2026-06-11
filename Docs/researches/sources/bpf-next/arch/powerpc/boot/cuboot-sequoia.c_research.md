# Research: sources/bpf-next/arch/powerpc/boot/cuboot-sequoia.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/cuboot-sequoia.c`
Purpose: Sequoia board wrapper. Key symbols and role mirror Rainier: `sequoia_fixups()` fixes 440EP clocks, EBC ranges, Denali memory size, and two MAC aliases, then `platform_init()` registers fixups and reset hook. Dependencies: 4xx/44x helpers. Risks/study: fixed frequency constants and alias-based NIC lookup.
