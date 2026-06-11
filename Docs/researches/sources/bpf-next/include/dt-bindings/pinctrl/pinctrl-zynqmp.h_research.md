# Research: sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-zynqmp.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-zynqmp.h`
Purpose: ZynqMP pinctrl constants for I/O voltage level and slew rate. Important symbols: `IO_STANDARD_LVCMOS33`, `IO_STANDARD_LVCMOS18`, `SLEW_RATE_FAST`, and `SLEW_RATE_SLOW`. Dependencies: none. Integration: DTS pin nodes use these values for per-MIO electrical setup. Risks/study: unlike plain Zynq, voltage selection here is a bit-valued choice, so avoid assuming cross-header compatibility.
