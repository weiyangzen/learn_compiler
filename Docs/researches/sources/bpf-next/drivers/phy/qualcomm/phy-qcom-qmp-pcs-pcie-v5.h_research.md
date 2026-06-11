# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v5.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v5.h`
Purpose: v5 PCIe PCS offset definitions.

Important symbols/configuration:
- Power-state configs, endpoint refclk drive, wakeup delays, oscillator-detect config/action, EQ config, preset P10 pre/post.

Dependencies/integration role:
- Supports v5-based `pciephy_v5_regs_layout` configs and their PCS_MISC table programming.

Risks:
- Header is narrower than v4; callers need other headers for generic PCS registers.

Study notes:
- v5 continues the same functional themes with shifted addresses.
