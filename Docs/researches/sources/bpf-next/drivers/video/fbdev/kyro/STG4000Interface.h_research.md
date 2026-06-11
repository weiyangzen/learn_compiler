# Research: sources/bpf-next/drivers/video/fbdev/kyro/STG4000Interface.h

Source group: `group-003486-96ba64e16169`
Grouped report: `Docs/researches/groups/group-003486-96ba64e16169_research.md`

## `sources/bpf-next/drivers/video/fbdev/kyro/STG4000Interface.h`
- Purpose: shared interface for the Kyro/STG4000 helper modules.
- Important symbols: declarations for RAMDAC init, VTG control, overlay control, and PLL/core-clock helpers.
- Dependencies: `video/kyro.h` for timing/ioctl structs and `struct pci_dev`; `STG4000REG` is expected from `STG4000Reg.h`.
- Integration role: decouples `fbdev.c` from the hardware helper implementations.
- Risks/study notes: small but central header; tracing overlay/video-mode behavior generally starts here to find the relevant helper implementation.
