# Research: sources/bpf-next/include/dt-bindings/reset/starfive,jh7110-crg.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/starfive,jh7110-crg.h`
Purpose: StarFive JH7110 reset IDs split by provider: `SYSCRG`, `AONCRG`, `STGCRG`, `ISPCRG`, and `VOUTCRG`. Important symbols include per-provider `*_END` constants and detailed sub-block naming for buses, codecs, PCIe, USB, and media pipelines. Dependencies/integration: DTS must choose the right reset provider node; the numeric values are provider-local. Risks/study notes: `*_END` is provider size metadata, and the multi-controller split is the main structural fact to retain.
