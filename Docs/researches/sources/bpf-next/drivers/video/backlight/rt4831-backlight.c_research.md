# Research: sources/bpf-next/drivers/video/backlight/rt4831-backlight.c

Source group: `group-003476-9a2bde1f6ae6`
Grouped report: `Docs/researches/groups/group-003476-9a2bde1f6ae6_research.md`

## `sources/bpf-next/drivers/video/backlight/rt4831-backlight.c`
Purpose: Richtek RT4831 backlight driver built around a parent regmap and firmware properties. It exposes a linear raw backlight, writing a 11-bit brightness split across `RT4831_REG_BLDIML`/`RT4831_REG_BLDIMH` and toggling `RT4831_BLEN_MASK`.

Important symbols/config: register/mask definitions (`RT4831_REG_BLCFG`, `RT4831_REG_ENABLE`, `RT4831_BLDIM*`, `RT4831_BLOVP_*`, `RT4831_BLOCP_*`) and `rt4831_parse_backlight_properties()` drive most behavior. Common properties are `max-brightness` and `default-brightness`; vendor properties include `richtek,pwm-enable`, `richtek,bled-ovp-sel`, `richtek,bled-ocp-microamp`, and mandatory `richtek,channel-use`.

Dependencies/integration role: depends on a parent regmap, device property APIs, DT binding constants, and the backlight class. Probe parses and programs the device before registering the backlight, then calls `backlight_update_status()` to push the default state.

Risks/study notes: brightness encoding is hardware-specific: user brightness `1..2048` becomes register value `0..2047`, while `0` means off. Property parsing is fairly strict, and missing `richtek,channel-use` is fatal. Update does not rollback if the brightness write succeeds but the final enable-bit update fails.
