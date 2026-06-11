# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v4.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v4.h`
Purpose: full v4 PCIe PCS register map.

Important symbols/configuration:
- Covers power-state configs, endpoint refclk controls, wakeup delays, internal aux clock config, oscillator detect config, equalization presets/configs, and `RXEQEVAL_TIME`.

Dependencies/integration role:
- Supplies offsets used by v4 init tables in the main driver.

Risks:
- Comment “same as PCS_MISC?” signals naming/history ambiguity; the physical block split is not obvious from the header alone.

Study notes:
- This is the most complete reference map among the PCIe PCS headers; later version headers often expose deltas rather than a full map.
