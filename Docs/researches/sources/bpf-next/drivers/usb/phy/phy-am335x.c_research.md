# Research: sources/bpf-next/drivers/usb/phy/phy-am335x.c

Source group: `group-003448-064503fa2656`
Grouped report: `Docs/researches/groups/group-003448-064503fa2656_research.md`

## `sources/bpf-next/drivers/usb/phy/phy-am335x.c`
- Purpose: AM335x USB PHY driver built on top of the generic PHY implementation plus the AM335x control-module hooks.
- Important symbols: `struct am335x_phy`, `am335x_init`, `am335x_shutdown`, `am335x_phy_probe`, PM callbacks.
- Dependencies/configuration: depends on `usb_phy_generic` helper creation, DT alias `"phy"` for ID discovery, `of_usb_get_dr_mode_by_phy()`, and the control-module provider from `phy-am335x-control.c`.
- Integration role: publishes a USB2 PHY device, powers it through the control module, and optionally enables PHY wakeup in suspend.
- Risks: if the control provider is absent probe returns `-EPROBE_DEFER`. Wakeup is intentionally disabled by default because it causes immediate wake from DS0; this is policy encoded in probe comments and `device_set_wakeup_enable(dev, false)`.
- Study notes: most heavy lifting comes from generic PHY creation; this file adds AM335x-specific power sequencing and PM policy.
