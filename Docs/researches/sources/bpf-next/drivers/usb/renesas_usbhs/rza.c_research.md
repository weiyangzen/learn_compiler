# Research: sources/bpf-next/drivers/usb/renesas_usbhs/rza.c

Source group: `group-003449-38c1f44de1f8`
Grouped report: `Docs/researches/groups/group-003449-38c1f44de1f8_research.md`

## `sources/bpf-next/drivers/usb/renesas_usbhs/rza.c`
- Purpose: RZ/A platform glue that selects the clock source, enables the internal USB PLL, and exits suspend mode for the controller.
- Important symbols/config: `usbhs_rza1_hardware_init()` and exported `usbhs_rza1_plat_info`; key register bits are `UCKSEL`, `UPLLE`, and `SUSPM`.
- Dependencies/integration: invoked through the generic platform-callback path in `common.c`; only provides `hardware_init` and `get_id`, not separate power on/off hooks.
- Risks/study notes: clock discovery uses global DT node-name lookups (`usb_x1`, `extal`) rather than local phandles; missing or unexpected clock-frequency values cause init failure.
