# Research: sources/bpf-next/include/dt-bindings/clock/imx8mn-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/imx8mn-clock.h`
i.MX8MN is similar to 8MM but adds aliases where video and VPU names collapse onto reused IDs (`VIDEO_PLL1 == VIDEO_PLL`, `VPU_PLL == M7_ALT_PLL`). Those aliases are the main risk and study point: the ABI preserves numeric identity while exposing alternate subsystem names, so tooling should not assume one macro name maps to one unique value.
