# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/extdev.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/extdev.h`
External device enumeration and lookup. It defines known extdev types (thermal/power sensors, HDCP EEPROM, etc.) and parse/find helpers returning bus/address/type. Integration role is discovery of off-chip helpers attached via I2C or similar. Study note: `nvbios_extdev_skip_probe()` hints at policy gating active probing.
