# Research: sources/bpf-next/drivers/video/backlight/rave-sp-backlight.c

Source group: `group-003476-9a2bde1f6ae6`
Grouped report: `Docs/researches/groups/group-003476-9a2bde1f6ae6_research.md`

## `sources/bpf-next/drivers/video/backlight/rave-sp-backlight.c`
Purpose: backlight shim for the RAVE SP controller, translating Linux backlight state into a single `RAVE_SP_CMD_SET_BACKLIGHT` command. `rave_sp_backlight_update_status()` maps logical power plus brightness into a byte where `BIT(7)` enables the LCD and the low bits carry intensity.

Important symbols/config: `RAVE_SP_BACKLIGHT_LCD_EN`, the fixed `rave_sp_backlight_props` (`type = BACKLIGHT_PLATFORM`, max 100, default 50), and `rave_sp_exec()` are the key pieces. Probe registers a backlight device and conditionally pushes an initial hardware state if the node is not referenced by a phandle.

Dependencies/integration role: depends on the `rave-sp` MFD protocol and the backlight core, with OF matching on `"zii,rave-sp-backlight"`. This is a thin command wrapper, not a policy-heavy driver.

Risks/study notes: update code fetches `struct rave_sp *` through `dev_get_drvdata(&bd->dev)` instead of `bl_get_data()`, so it relies on backlight-core device driver-data placement rather than the usual typed accessor. Probe also assumes `dev->of_node` exists when reading `phandle`. There is no separate brightness table or register readback path.
