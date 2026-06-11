# Research: sources/bpf-next/include/dt-bindings/reset/fsl,imx8ulp-sim-lpav.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/fsl,imx8ulp-sim-lpav.h`
Purpose: i.MX8ULP LPAV reset IDs. Important symbols: HiFi4 debug/core/stall and DSI byte/esc/dpi resets. Dependencies: none. Integration: DTS reset consumers within the LPAV subsystem use these values. Risks/study: includes a runstall control alongside true resets, similar to some other NXP reset headers.
