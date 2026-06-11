# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-usb-v8.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-usb-v8.h`
Purpose: V8 USB PCS register-offset map only; it names MMIO locations for USB-specific power-state, LFPS, receiver-detect, and equalization timing controls. Important symbols are `QPHY_V8_PCS_USB_POWER_STATE_CONFIG1..4`, `...AUTONOMOUS_MODE_*`, `...LFPS_*`, and `...RXEQTRAINING_*`, which show this block handles low-power signaling and USB link bring-up timing. Dependency/integration role: included by a Qualcomm QMP PHY driver that already knows the PCS base and writes these offsets for V8 USB PHYs. Risks/study notes: no bitfields or semantics are provided, so correctness depends entirely on outside programming tables; V8 USB has its own namespace rather than sharing generic PCS names, which matters when tracing USB-only tuning paths.
