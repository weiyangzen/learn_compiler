# Research: sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-zynq.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-zynq.h`
Purpose: Zynq MIO I/O-standard constants. Important symbols: `IO_STANDARD_LVCMOS18/25/33` and `IO_STANDARD_HSTL`. Dependencies: none. Integration: DTS pin configuration nodes use these to select supply/interface standards. Risks/study: numeric choices are opaque ABI values rather than electrical voltages alone, so driver/docs must stay aligned.
