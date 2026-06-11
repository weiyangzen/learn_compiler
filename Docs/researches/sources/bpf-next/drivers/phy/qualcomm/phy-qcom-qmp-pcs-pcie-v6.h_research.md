# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v6.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v6.h`
Purpose: v6 PCIe PCS offset definitions differing from v5.

Important symbols/configuration:
- EQ config, RXEQ eval time, power-state configs, endpoint refclk drive, oscillator-detect actions, lane1 signal controls.

Dependencies/integration role:
- Used by v6-based RC/EP PCS_MISC and lane1 programming, e.g. `sm8550`-derived data.

Risks:
- Narrow delta header; not a complete v6 PCS map.

Study notes:
- The comment explicitly frames this as “different offsets than V5,” so treat it as a migration aid.
