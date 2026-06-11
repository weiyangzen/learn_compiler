# Research: sources/bpf-next/drivers/usb/renesas_usbhs/rcar2.c

Source group: `group-003449-38c1f44de1f8`
Grouped report: `Docs/researches/groups/group-003449-38c1f44de1f8_research.md`

## `sources/bpf-next/drivers/usb/renesas_usbhs/rcar2.c`
- Purpose: R-Car Gen2 platform glue for generic PHY acquisition and PHY-powered controller on/off sequencing.
- Important symbols/config: `usbhs_rcar2_hardware_init()`, `usbhs_rcar2_hardware_exit()`, `usbhs_rcar2_power_ctrl()`, and exported `usbhs_rcar_gen2_plat_info`.
- Dependencies/integration: selected from OF match data in `common.c`; uses the generic PHY framework to populate `priv->phy` and power the controller.
- Risks/study notes: behavior depends on `CONFIG_GENERIC_PHY`; without it, init returns `-ENXIO`, so this platform glue is not a no-op fallback.
