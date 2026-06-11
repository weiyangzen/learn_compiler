# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-com-v4.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-com-v4.h`
Purpose: V4 COM register map with expanded SSC step-size fields, per-mode endpoint divider control, extra loop gain terms, and binary VCO calibration compare outputs. Important symbols include `SSC_STEP_SIZE{1,2,3}_MODE{0,1}`, `CLK_EP_DIV_MODE*`, `INTEGLOOP_P_PATH_GAIN*`, `HSCLK_HS_SWITCH_SEL`, `CMN_MODE`, `VCO_DC_LEVEL_CTRL`, and `BIN_VCOCAL_*`. Dependency/integration role: defines the common PLL control plane for V4 PHYs used by USB/PCIe. Risks/study notes: V4 is the point where COM tuning becomes more granular; field proliferation increases the chance of incomplete initialization when porting tables.
