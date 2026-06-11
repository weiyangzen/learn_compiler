# Research: sources/bpf-next/arch/mips/sgi-ip32/Makefile

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip32/Makefile`
- Purpose: build manifest for SGI IP32/O2 support.
- Key symbols/configuration: always builds bus error, IRQ, platform, setup, reset, CRIME, memory, and DMA support.
- Dependencies/integration: shows CRIME/MACE support is split across common files plus platform-specific wiring.
- Risks/study notes: no config-gated console/SMP objects in this subset.
