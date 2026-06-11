# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-usb-v4.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-usb-v4.h`
Purpose: v4 USB3 PCS offset definitions.

Important symbols/configuration:
- Autonomous mode, LFPS signaling timing, RXEQ training timing, receiver detect delay, signal-detect startup timer, test control.

Dependencies/integration role:
- USB QMP drivers use this for protocol timing/programming.

Risks:
- Mostly timing/config registers; values are likely platform-sensitive.

Study notes:
- LFPS and RXEQ training dominate the USB PCS control surface.
