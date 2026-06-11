# Research: sources/bpf-next/drivers/usb/host/ohci-da8xx.c

Source group: `group-003434-1ec109050a06`
Grouped report: `Docs/researches/groups/group-003434-1ec109050a06_research.md`

## `sources/bpf-next/drivers/usb/host/ohci-da8xx.c`
- Purpose: TI DA8xx/OMAP-L1x OHCI bus glue that layers PHY/clock/regulator management and custom root-hub power/overcurrent behavior on top of the generic OHCI core.
- Important symbols/config: `struct da8xx_ohci_hcd` holds the HCD, USB11 clock/PHY, optional VBUS regulator, regulator notifier, and optional OC GPIO; `ohci_da8xx_reset()` corrects the hardware’s misreported root-hub topology; `orig_ohci_hub_control`/`orig_ohci_hub_status_data` preserve generic handlers before override.
- Dependencies: generic OHCI core plus Linux clk/phy/regulator/gpio/platform APIs and DT matching via `"ti,da830-ohci"`.
- Integration role: probe allocates an HCD with private state, acquires resources, installs overcurrent IRQ/notifier support, maps registers, and calls `usb_add_hcd`; hub overrides expose board-level power and OC state back through USB hub requests.
- Risks: `ocic_mask` is a file-global `volatile u16`, so overcurrent state is not scoped per controller instance; power/OC logic is split between GPIO and regulator paths; reset/hub behavior relies on board-specific correction because hardware advertises two ports while only one is wired.
- Study notes: focus on `ohci_da8xx_reset()` and the hub overrides, since that is where the generic OHCI view is reshaped to match DA8xx hardware reality.
