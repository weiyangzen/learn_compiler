# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7622-infracfg.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7622-infracfg.c`
- Purpose: MT7622 infra controller driver with one CPU mux, a handful of infra gates, and simple reset support.
- Important symbols/config: `cpu_muxes[]` exposes `infra_mux1_sel`; `infra_clks[]` includes debug, TRNG, audio, IRRX, APXGPT, PMIC; reset bank at `0x30`.
- Dependencies/integration: Probe order is reset controller, gates, cpumuxes, provider. Uses `clk-cpumux.h` and `reset.h`.
- Risks: Small gate coverage may tempt overgeneralization; most infra functionality is elsewhere in MT7622 clock files.
- Study notes: Read together with `clk-mt7622.c`, which defines most upstream sources used here.
