# Research: sources/bpf-next/include/dt-bindings/sound/fsl-imx-audmux.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/sound/fsl-imx-audmux.h`
Rich i.MX AUDMUX binding header defining port IDs and register-field helper macros for multiple hardware generations. Important symbols are port selectors (`MX27_*`, `MX31_*`, `MX51_*`) and bitfield constructors like `IMX_AUDMUX_V1_PCR_*` / `V2_PTCR_*` / `V2_PDCR_*`, which drivers or board code can use to build register values. Risk: V1 and V2 helpers target different IP layouts, so mixing them would silently program wrong bits.
