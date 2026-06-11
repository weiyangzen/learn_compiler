# Research: sources/bpf-next/include/dt-bindings/clock/mediatek,mt8188-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mt8188-clk.h`
Purpose: large MT8188 binding header enumerating clock IDs across top clockgen, infra/peri, PLLs, multimedia, ISP, camera, VDEC/VENC, and display domains. Important symbols include the very large `CLK_TOP_*` space ending at `CLK_TOP_NR_CLK`, per-subsystem sentinels (`*_NR_CLK`), and wrapper-specific I2C clock groups such as `CLK_IMP_IIC_WRAP_C_*`.
Dependencies/integration: ties DT clock specifiers to subsystem drivers for a complex SoC with many independent clock providers. Risks/study notes: this file mixes root clocks, mux selections, fractional/divided PLL outputs, and gate clocks in one namespace per provider; the repeated “LARB/GALS/ASYNC” naming is a clue to interconnect and memory path dependencies that clock drivers must preserve.
