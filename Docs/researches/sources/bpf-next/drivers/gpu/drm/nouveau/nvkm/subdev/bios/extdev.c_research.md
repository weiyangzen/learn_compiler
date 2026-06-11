# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/extdev.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/extdev.c`
Purpose: parser for “external device” tables referenced from DCB, such as external sensors/controllers. Important symbols: `extdev_table()`, `nvbios_extdev_skip_probe()`, `nvbios_extdev_parse()`, `nvbios_extdev_find()`. Dependencies/integration: relies on DCB version `0x30/0x40/0x41`; consumed by ICCSENSE parsing to determine resistor-channel count by chip type. Risks/study: only a few DCB versions are accepted, and unsupported layouts simply look absent.
