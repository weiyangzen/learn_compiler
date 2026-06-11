# Research: sources/bpf-next/drivers/soc/microchip/mpfs-control-scb.c

Source group: `group-003290-6d674111fde8`
Grouped report: `Docs/researches/groups/group-003290-6d674111fde8_research.md`

## `sources/bpf-next/drivers/soc/microchip/mpfs-control-scb.c`
- Purpose: minimal MFD parent driver for the PolarFire control SCB syscon node.
- Important symbols: `mpfs_control_scb_devs[]` exposes one child cell, `"mpfs-tvs"`.
- Dependencies/integration: matches `microchip,mpfs-control-scb` and calls `devm_mfd_add_devices()` in probe; it relies on generic MFD/syscon infrastructure rather than direct register access.
- Risks/study notes: no private state or error-recovery complexity; this file is mostly DT-to-child-device plumbing.
