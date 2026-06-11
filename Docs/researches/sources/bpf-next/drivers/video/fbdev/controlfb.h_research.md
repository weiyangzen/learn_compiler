# Research: sources/bpf-next/drivers/video/fbdev/controlfb.h

Source group: `group-003482-16b20b8a5e95`
Grouped report: `Docs/researches/groups/group-003482-16b20b8a5e95_research.md`

## `sources/bpf-next/drivers/video/fbdev/controlfb.h`
Purpose: hardware description header for `controlfb`, defining register maps, timing register packing, VRAM offset constants, and supported Mac mode capability tables. Important symbols/config: `struct cmap_regs`, `struct control_regs`, `struct control_regints`, `struct control_regvals`, `CTRLFB_OFF`, and `control_mac_modes[]` describing max color depth by video mode and VRAM size. Dependencies/integration: consumed directly by `controlfb.c`; register structs assume padded 16-byte spacing and big-endian MMIO access patterns handled in the C file. Risks: static mode capability table is policy encoded in source, not discoverable from hardware; any mismatch between struct layout and hardware spacing is catastrophic. Study notes: this file is the ABI map for the driver’s register programming logic.
