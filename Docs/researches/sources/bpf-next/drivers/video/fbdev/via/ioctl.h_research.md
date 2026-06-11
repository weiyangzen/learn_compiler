# Research: sources/bpf-next/drivers/video/fbdev/via/ioctl.h

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/ioctl.h`
Purpose: declares VIA-specific ioctl numbers and the stable-ish UAPI-ish structs consumed by `viafbdev.c`. Important symbols: command constants `VIAFB_GET_*`, device flags (`CRT_Device`, `LCD_Device`, `DVI_Device`, etc.), `struct device_t`, `struct viafb_ioctl_info`, `struct viafb_ioctl_mode`, `struct viafb_ioctl_setting`. Dependencies/integration: shared by kernel-side ioctl dispatcher and whatever userspace tooling expects these numeric codes/layouts. Risks/study notes: structs use bitfields and fixed-size reserved padding, so ABI compatibility depends on compiler/layout assumptions; comments suggest expansion over time, but there is no visible compat-layer handling.
