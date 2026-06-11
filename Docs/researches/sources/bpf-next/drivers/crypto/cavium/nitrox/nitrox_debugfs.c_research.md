# Research: sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_debugfs.c

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_debugfs.c`
- Purpose: debugfs reporting for firmware versions, device identity, and request statistics.
- Important symbols/config: `firmware_show`, `device_show`, `stats_show`, and `nitrox_debugfs_{init,exit}`.
- Dependencies/integration/risk: depends on `struct nitrox_device` hardware/stats fields. Risk: `debugfs_create_dir(KBUILD_MODNAME, NULL)` is not per-device, so multiple devices would contend for one top-level directory name.
