# Research: sources/bpf-next/include/dt-bindings/clock/mediatek,mt6795-clk.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mt6795-clk.h`
MT6795 is a large consolidated MediaTek binding spanning TOPCKGEN, APMIXED_SYS, INFRA_SYS, PERI_SYS, MFG, MM_SYS, VDEC_SYS, and VENC_SYS. It mixes root-derived clocks, muxes, and local gate domains in one file, so the main risk is cross-domain confusion; study by section headers because numbering restarts within each provider block.
