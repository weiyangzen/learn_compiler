# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-com-v6.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-com-v6.h`
Purpose: V6 COM register map with a noticeably different layout: mode1 register cluster first, then mode0, then shared controls, then adaptive analog controls. Important symbols include per-mode SSC/CP/PLL/divider/lock comparator programming, shared `BG_TIMER`, `PLL_POST_DIV_MUX`, `CMN_CONFIG_1`, auto-gain-adjust controls, `ADDITIONAL_MISC*`, and adaptive RC/CC/CP registers at `0x268+`. Dependency/integration role: foundational PLL/clock register binding for V6 PHYs. Risks/study notes: this is not a minor increment over V5; address packing and register naming changed enough that reuse must be deliberate.
