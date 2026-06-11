# Research: sources/bpf-next/include/dt-bindings/clock/r8a7795-cpg-mssr.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/r8a7795-cpg-mssr.h`
Purpose: core-clock binding for R8A7795, including ES2.0 additions. Key symbols: broad divider families, `SSP1/2`, `RPC`, `HDMI`, `CSI0`, and extra ES2.0 `S0D2/3/6/8/12` IDs. Dependencies: `renesas-cpg-mssr.h`. Integration: one header serves multiple silicon revisions. Risks/study: appended ES2.0 IDs are ABI-visible revision extensions, not replacements.
