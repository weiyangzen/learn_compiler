# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-usb-v7.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-usb-v7.h`
Purpose: compact v7 USB3 PCS offset definitions.

Important symbols/configuration:
- Same small set as v6: power, autonomous mode, LFPS IRQ/timing, RXEQ DFE timing, receiver detect delay.

Dependencies/integration role:
- Versioned USB PCS offsets for v7 PHYs.

Risks:
- Because v6/v7 lists are nearly identical, version mismatches may go unnoticed until hardware-specific behavior diverges.

Study notes:
- In this subset, v7 looks like a straightforward carry-forward of the minimal v6 USB PCS interface.
