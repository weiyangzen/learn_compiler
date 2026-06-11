# Research: sources/bpf-next/drivers/staging/greybus/gbphy.c

Source group: `group-003317-2b69b7349fe6`
Grouped report: `Docs/researches/groups/group-003317-2b69b7349fe6_research.md`

## `sources/bpf-next/drivers/staging/greybus/gbphy.c`
- Purpose: implements the Greybus bridged-PHY bus. It turns each CPort in a bridged-phy bundle into a child `gbphy_device` so protocol-specific bridge drivers can bind like normal Linux bus drivers.
- Important symbols: `struct gbphy_host` tracks all child devices for a bundle; `gbphy_bus_type` defines match/probe/remove/uevent; `gb_gbphy_register_driver()` / `gb_gbphy_deregister_driver()` export the registration API for gbphy drivers.
- Configuration/integration role: each child device exposes `protocol_id` sysfs and rich uevent metadata (`BUS`, `MODULE`, `INTERFACE`, `GREYBUS_ID`, `BUNDLE_CLASS`, `PROTOCOL_ID`), enabling userspace/hotplug decisions.
- Dependencies: Greybus bundle descriptors, Linux device model, runtime PM on parent bundle and child gbphy devices, `ida` for stable child IDs.
- Risks: one child is created per CPort regardless of whether any gbphy driver exists; parent PM and child PM must stay consistent; probe/remove expect gbphy client drivers to follow runtime-PM conventions documented in comments.
- Study notes: this file is the key architectural bridge for GPIO/I2C/PWM and similar protocol drivers in this directory.
