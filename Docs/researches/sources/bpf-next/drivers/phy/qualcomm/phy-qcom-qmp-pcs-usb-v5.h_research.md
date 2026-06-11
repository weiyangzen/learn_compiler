# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-usb-v5.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-usb-v5.h`
Purpose: v5 USB3 PCS offset definitions.

Important symbols/configuration:
- Extends v4 with `LFPS_CONFIG1` and `RXTERMINATION_DLY_SEL`; offsets shift after `0x028`.

Dependencies/integration role:
- Later USB PHY drivers should use this instead of v4.

Risks:
- Near-identical register names with shifted offsets make accidental cross-version reuse dangerous.

Study notes:
- Useful example of why this codebase keeps per-version headers instead of one shared map.
