# Research: sources/bpf-next/arch/powerpc/platforms/85xx/mpc8536_ds.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/85xx/mpc8536_ds.c`
- Purpose/role: minimal machine file for MPC8536 DS.
- Key symbols/deps: `define_machine(mpc8536_ds)`, MPIC setup, `fsl_pci_assign_primary()`, `swiotlb_detect_4g()`.
- Risks/study notes: pure glue; any board quirks must live elsewhere.
