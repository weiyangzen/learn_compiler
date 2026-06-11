# Research: sources/bpf-next/include/dt-bindings/power/imx8ulp-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/imx8ulp-power.h`
Purpose: i.MX8ULP power-domain IDs. Important symbols: DMA, FlexSPI, USB, USDHC, display, GPU2D/3D, HiFi4, ISI, MIPI, and PXP domains. Dependencies: none. Integration: DTS power-domain properties reference these indices on the i.MX8ULP controller. Risks/study: `USDHC2_USB1` is a combined/shared domain name worth noting during dependency review.
