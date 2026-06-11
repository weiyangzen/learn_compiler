# Research: sources/bpf-next/include/dt-bindings/clock/mt8192-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mt8192-clk.h`
Purpose: MT8192 clock IDs for topckgen, infra, pericfg, apmixed, SCP ADSP, multiple I2C wraps, audio, MSDC, GPU, MM, image, video, camera, IPE, and MDP. Important symbols include wide selector coverage in `CLK_TOP_*_SEL`, explicit APLL divider exports, and multiple provider-local blocks for storage and camera.
Dependencies/integration: matches a highly partitioned clock topology with distinct provider instances. Risks/study notes: there are separate `VDECSYS_SOC` and `VDECSYS` groups, plus multiple I2C wrapper providers; consumer/provider matching is essential because IDs repeat across providers.
