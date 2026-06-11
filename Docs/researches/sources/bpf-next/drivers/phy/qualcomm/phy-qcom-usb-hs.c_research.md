# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-usb-hs.c

Source group: `group-002985-4889f7c5c280`
Grouped report: `Docs/researches/groups/group-002985-4889f7c5c280_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-usb-hs.c`
- Purpose: Qualcomm ULPI-based USB HS PHY driver that programs vendor ULPI registers, controls rails/clocks/resets, and optionally tracks VBUS via extcon.
- Important symbols/config: `struct ulpi_seq` models a DT-provided init script (`qcom,init-seq`). `qcom_usb_hs_phy_set_mode()` either configures ULPI interrupt generation or drives `ULPI_MISC_A_VBUSVLDEXTSEL` depending on whether an extcon-backed VBUS notifier is present.
- Dependencies/integration: built as a ULPI driver, not a platform driver. Uses generic PHY, ULPI core, two clocks, two regulators, optional POR reset, and optional extcon.
- Runtime behavior: `power_on()` enables clocks/rails, writes the ULPI init sequence, optionally resets the PHY, then registers an extcon notifier if VBUS is externally supplied. `power_off()` unregisters the notifier and turns supplies/clocks off.
- Risks/study notes: power-off/error unwinds disable rails and clocks but do not restore regulator load or voltage settings. The init sequence is opaque vendor data from DT, so correctness depends heavily on board firmware/device-tree content.
