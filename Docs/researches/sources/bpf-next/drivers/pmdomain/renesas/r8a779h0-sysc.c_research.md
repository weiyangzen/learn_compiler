# Research: sources/bpf-next/drivers/pmdomain/renesas/r8a779h0-sysc.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/renesas/r8a779h0-sysc.c`
Purpose: R-Car V4M/R8A779H0 Gen4 SYSC topology. Important symbols: `r8a779h0_areas[]`, `r8a779h0_sysc_info`; root `c4`, CPU and coprocessor/accelerator domains, plus PCI and PHY subdomain. Dependencies/integration: DT binding header differs (`renesas,r8a779h0-sysc.h`), then normal `rcar-gen4-sysc` consumption. Risks/study notes: many domains are attached to `c4` instead of always-on, so root-parent interpretation matters.
