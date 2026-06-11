# Research: sources/bpf-next/drivers/pmdomain/renesas/r8a774e1-sysc.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/renesas/r8a774e1-sysc.c`
Purpose: RZ/G2H/R8A774E1 SYSC table. Important symbols: `r8a774e1_areas[]`, `r8a774e1_sysc_info`; includes CA57/CA53 clusters, A3VP/A3VC, and a long 3DG chain through `3dg-e`, plus extmask config. Dependencies/integration: standard `rcar-sysc` data source. Risks/study notes: deep graphics chain means parent ordering is important for genpd subdomains.
