# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-ufs-v4.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-ufs-v4.h`
Purpose: fuller v4 UFS PCS register map.

Important symbols/configuration:
- Start/power/reset, timer setup, PLL control, BIST, HSGEAR capability, debug bus, linecfg disable, ready status, termination and multi-lane control.

Dependencies/integration role:
- UFS bring-up data/header for v4 hardware.

Risks:
- More knobs mean more dependence on exact per-SoC tuning values.

Study notes:
- This looks structurally closer to later UFS versions; v4 is a major expansion over v2/v3.
