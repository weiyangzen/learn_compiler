# Research: sources/bpf-next/drivers/pmdomain/renesas/r8a774b1-sysc.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/renesas/r8a774b1-sysc.c`
Purpose: RZ/G2N/R8A774B1 SYSC table with extra external-request mask configuration. Important symbols: `r8a774b1_areas[]`, `r8a774b1_sysc_info`, and `.extmask_offs = 0x2f8`, `.extmask_val = BIT(0)`. Dependencies/integration: core `rcar-sysc` uses extmask fields around transitions. Risks/study notes: this is one of the SoCs where external request masking is required; missing that would change transition behavior around CPU/3DG domains.
