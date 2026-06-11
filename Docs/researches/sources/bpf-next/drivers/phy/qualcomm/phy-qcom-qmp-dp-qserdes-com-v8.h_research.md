# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-qserdes-com-v8.h

Source group: `group-002981-db3f5d54df73`
Grouped report: `Docs/researches/groups/group-002981-db3f5d54df73_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-qserdes-com-v8.h`
- Purpose: register-offset catalog for the dedicated DP QSERDES COM block on V8 hardware.
- Important symbols: offsets for HS clock selection, lock compare, SSC, PLL control, `RESETSM_CNTRL`, `CLK_FWD_CONFIG_1`, `CMN_STATUS`, and `C_READY_STATUS`.
- Dependencies/integration: not included by the visible drivers here, but clearly intended to support V8 DP SerDes programming in other translation units or future refactors.
- Risks: since it is not visibly consumed in this subset, divergence from the USB43 COM naming scheme would be easy to miss.
- Study notes: names mirror many of the V8 USB43 COM fields used in the combo driver, suggesting parallel register topology between dedicated DP and combo blocks.
