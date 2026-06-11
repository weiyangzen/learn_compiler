# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-usb43-pcs-v8.h

Source group: `group-002984-cbe50afbc1c0`
Grouped report: `Docs/researches/groups/group-002984-cbe50afbc1c0_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-usb43-pcs-v8.h`
- Purpose: raw register-offset header for the V8 USB4.3 PCS block.
- Important symbols/configuration: defines offsets for reset/start/powerdown/status plus lock-detect, refgen, receiver-detect delay, align-detect, RX, and EQ configuration registers such as `QPHY_V8_USB43_PCS_SW_RESET`, `..._PCS_STATUS1`, `..._LOCK_DETECT_CONFIG*`, and `..._PCS_TX_RX_CONFIG`.
- Dependencies: compile-time only; intended to be consumed by driver init tables or register-layout arrays.
- Integration role: acts as ABI glue between C drivers and the hardware register map. There is no logic here; correctness depends entirely on the constants matching the hardware block.
- Risks: any offset typo silently misprograms hardware and is hard to diagnose because callers will still compile and run.
- Study notes: the names follow the same grouping style as other Qualcomm PCS headers, so comparing prefix patterns is the easiest way to map them into existing driver code.
