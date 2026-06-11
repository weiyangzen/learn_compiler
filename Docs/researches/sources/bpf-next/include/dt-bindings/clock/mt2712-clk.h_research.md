# Research: sources/bpf-next/include/dt-bindings/clock/mt2712-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mt2712-clk.h`
Purpose: MT2712 binding header with separate `APMIXEDSYS`, `TOPCKGEN`, infra/peri, MCU, multimedia, image, BDP, VDEC/VENC, and JPEG decode groups. Important symbols include top muxes and APLL divider/powerdown entries, plus many MM/display/video clocks.
Dependencies/integration: designed for multiple provider instances and a broad multimedia/display pipeline. Risks/study notes: this file interleaves clock sources, mux selects, enable bits, and divider controls; names like `*_EN`, `*_SEL`, and `*_PDN*` should be read literally rather than as interchangeable clocks.
