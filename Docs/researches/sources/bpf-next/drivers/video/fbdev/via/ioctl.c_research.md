# Research: sources/bpf-next/drivers/video/fbdev/via/ioctl.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/ioctl.c`
Purpose: implements a small ioctl-facing bridge for driver info reporting and hotplug policy. Important symbols: `viafb_ioctl_get_viafb_info()` fills `struct viafb_ioctl_info` from `viaparinfo->chip_info->gfx_chip_name`; `viafb_ioctl_hotplug()` prefers DVI over CRT, mutates global device-state flags, and calls `viafb_set_iga_path()`. Dependencies/integration: depends on `global.h` globals (`viaparinfo`, `viafb_DeviceStatus`, `viafb_*_ON`) and user-copy helpers; called from the large ioctl switch in `viafbdev.c`. Risks/study notes: device-ID mapping switch is incomplete for newer chips visible elsewhere (`CN750`, `VX800`, `VX855`, `VX900` absent here), and hotplug logic ignores its `hres/vres/bpp` inputs, so it is stateful output switching rather than full reprobe/retrain.
