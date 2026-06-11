# Research: sources/bpf-next/drivers/pmdomain/renesas/r8a779a0-sysc.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/renesas/r8a779a0-sysc.c`
Purpose: R-Car V3U/R8A779A0 Gen4 SYSC topology table. Important symbols: `r8a779a0_areas[]` uses `struct rcar_gen4_sysc_area`, and `r8a779a0_sysc_info`; describes multi-cluster CPU hierarchy (`a3e*`/`a2e*d*`/`a1e*d*c*`) plus graphics, video, ISP, IR, CNN, DSP domains. Dependencies/integration: consumed by `rcar-gen4-sysc.c`, not the older `rcar-sysc` backend. Risks/study notes: Gen4 areas use `pdr`/parent/flags only, so compare this schema against older `chan_offs`/`isr_bit` tables.
