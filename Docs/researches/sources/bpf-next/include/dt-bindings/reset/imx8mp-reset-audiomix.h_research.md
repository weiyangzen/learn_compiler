# Research: sources/bpf-next/include/dt-bindings/reset/imx8mp-reset-audiomix.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/imx8mp-reset-audiomix.h`
Purpose: i.MX8MP AudioMix-local reset IDs. Important symbols: EARC reset, EARC PHY reset, and DSP runstall. Dependencies: none. Integration: DTS reset consumers inside the AudioMix block use these values. Risks/study: includes runstall, so semantics are broader than simple reset assertion.
