# Research: sources/bpf-next/include/dt-bindings/pinctrl/sun4i-a10.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/sun4i-a10.h`
Purpose: Allwinner A10 electrical pinctrl constants. Important symbols: drive strength enums `SUN4I_PINCTRL_*_MA` and pull selectors `SUN4I_PINCTRL_*`. Dependencies: none. Integration: DTS pin configuration nodes use these stable values for drive/pull settings. Risks/study: very small ABI surface, but reused across old Allwinner boards so values are effectively frozen.
