# Research: sources/bpf-next/drivers/extcon/extcon-usb-gpio.c

Source group: `group-001285-4b70837d856e`
Grouped report: `Docs/researches/groups/group-001285-4b70837d856e_research.md`

## `sources/bpf-next/drivers/extcon/extcon-usb-gpio.c`
Purpose: generic GPIO-backed USB extcon driver for simple ID/VBUS-based USB/OTG detection.

Important symbols/configuration:
- `struct usb_extcon_info` contains optional ID/VBUS GPIOs, their IRQs, extcon device, and delayed debounce work.
- `usb_extcon_detect_cable()` implements the state table documented in comments: `USB_HOST` wins whenever ID is low; `USB` is only asserted when ID is high and VBUS is high.
- Probe requires at least one of `"id"` or `"vbus"` GPIOs, sets hardware debounce if supported, falls back to software debounce otherwise, requests both edge IRQs, and performs initial detection.
- Suspend/resume manage wake IRQ enablement and optionally switch pinctrl sleep/default states when wakeup is not used.

Dependencies/integration:
- Pure GPIO + extcon driver, with optional pinctrl PM support.
- DT compatible: `"linux,extcon-usb-gpio"`; platform ID also supported.

Risks:
- State model is intentionally simplified; with only one signal available, the code synthesizes the other (`ID=1` or `VBUS=ID`), which may not match all board wiring assumptions.
- `extcon_set_state_sync()` ordering clears inactive states first, which is correct but can transiently emit separate notifications rather than an atomic composite update.
- No extcon property capabilities are advertised; only raw cable states are exposed.

Study notes:
- This file is the reference minimal extcon pattern reused conceptually by `extcon-qcom-spmi-misc.c`.
- The long comment above `usb_extcon_detect_cable()` is the behavioral contract; the implementation follows it closely.
