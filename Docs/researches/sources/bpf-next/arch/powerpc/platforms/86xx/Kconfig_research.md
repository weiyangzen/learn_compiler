# Research: sources/bpf-next/arch/powerpc/platforms/86xx/Kconfig

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/86xx/Kconfig`
- Purpose/role: Kconfig menu for 86xx/e600-based boards and the hidden `MPC8641` SoC umbrella option.
- Key symbols/deps: board configs `GEF_PPC9A`, `GEF_SBC310`, `GEF_SBC610`, `MVME7100`; `MPC8641` default logic and selects for PCI/MPIC/UDBG.
- Risks/study notes: platform menu is small and board-focused; `MPC8641` is the actual common SoC capability switch.
