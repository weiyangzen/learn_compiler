# Research: sources/bpf-next/include/dt-bindings/power/imx8mp-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/imx8mp-power.h`
Purpose: i.MX8MP power-domain IDs across several blocks. Important symbols: many top-level domains plus dedicated sub-block spaces for `HSIOBLK`, `MEDIABLK`, `HDMIBLK`, and `VPUBLK`. Dependencies: none. Integration: DTS and drivers use this header to keep multiple controller-local ID spaces synchronized. Risks/study: this file is dense and multi-namespace; study it alongside the corresponding power-controller nodes rather than as one flat enum.
