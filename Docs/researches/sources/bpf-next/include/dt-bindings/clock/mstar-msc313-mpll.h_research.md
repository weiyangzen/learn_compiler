# Research: sources/bpf-next/include/dt-bindings/clock/mstar-msc313-mpll.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mstar-msc313-mpll.h`
Purpose: output selector IDs for the MStar/SigmaStar MSC313 MPLL divider outputs. Important symbols are divisor-named IDs like `MSTAR_MSC313_MPLL_DIV2` through `DIV10`.
Dependencies/integration: consumers reference specific MPLL divided outputs rather than arbitrary numeric clocks. Risks/study notes: numbering starts at `1`, not `0`, so code assuming zero-based indexing would be wrong.
