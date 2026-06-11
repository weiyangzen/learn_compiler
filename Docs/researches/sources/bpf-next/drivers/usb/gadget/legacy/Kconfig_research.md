# Research: sources/bpf-next/drivers/usb/gadget/legacy/Kconfig

Source group: `group-003420-38763599e2b9`
Grouped report: `Docs/researches/groups/group-003420-38763599e2b9_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/Kconfig`
- Purpose: declares Kconfig options for precomposed legacy USB gadget drivers and the function selections they require.
- Important symbols/config: `USB_G_WEBCAM` selects `USB_F_UVC` plus VB2 backends; legacy composite drivers like `USB_AUDIO`, `USB_ETH`, `USB_G_MULTI`, `USB_G_HID`, `USB_FUNCTIONFS` pull in function-library dependencies via `select`.
- Dependencies/integration: this menu is the build-time entry point for the `legacy/` drivers and determines which function modules/composite drivers are compiled.
- Risks: heavy use of `select` can force dependencies in surprising ways; several choices alter protocol composition materially (`USB_ETH_RNDIS`, `USB_ETH_EEM`, `GADGET_UAC1[_LEGACY]`).
- Study notes: `USB_G_WEBCAM` is the legacy wrapper around the same UVC function code examined above, not a separate streaming implementation.
