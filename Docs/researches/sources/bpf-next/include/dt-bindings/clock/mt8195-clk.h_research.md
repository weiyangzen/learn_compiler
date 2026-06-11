# Research: sources/bpf-next/include/dt-bindings/clock/mt8195-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mt8195-clk.h`
Purpose: MT8195 binding header defining one of the largest MediaTek clock maps here: top clocks, infra AO, PLLs, SCP ADSP, pericfg, I2C wraps, GPU, multiple VPP/WPE/IMG/CAM/VDEC/VENC/VDO domains. Important symbols include massive `CLK_TOP_*` exports and numerous multimedia/display subsystem-local IDs with `NR_CLK`.
Dependencies/integration: intended for many DT clock providers spanning audio, camera, video, display, interconnect, storage, and USB/PCIe. Risks/study notes: the file mixes root PLLs, mux outputs, clocks for async links/relays/gals, and leaf gates; understanding provider grouping is more important than the absolute numeric values.
