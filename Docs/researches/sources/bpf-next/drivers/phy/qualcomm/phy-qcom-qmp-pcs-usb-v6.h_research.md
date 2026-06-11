# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-usb-v6.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-usb-v6.h`
Purpose: compact v6 USB3 PCS offset definitions.

Important symbols/configuration:
- Power state config, autonomous mode control, LFPS IRQ clear/high-count, RXEQ DFE timing, receiver detect delay.

Dependencies/integration role:
- Minimal header for the subset of v6 USB PCS registers visible to current drivers.

Risks:
- Not a full map; readers should not assume missing registers do not exist.

Study notes:
- Later USB headers here are intentionally minimal and task-focused.
