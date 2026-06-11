# Research: sources/bpf-next/drivers/video/fbdev/bw2.c

Source group: `group-003481-6126cdebb91e`
Grouped report: `Docs/researches/groups/group-003481-6126cdebb91e_research.md`

## `sources/bpf-next/drivers/video/fbdev/bw2.c`
- OpenFirmware/SBus fbdev driver for the monochrome Sun BWTWO adapter: maps control registers and framebuffer RAM, derives default timing from hardware status when OF properties are absent, and exposes standard sbusfb mmap/ioctl helpers plus software blanking.
- Key pieces: `bw2_blank()`, `bw2_do_default_mode()` with monitor-specific register scripts, `bw2_probe()`/`bw2_remove()`, `bw2_sbusfb_mmap()` and `bw2_sbusfb_ioctl()`. Dependencies are OF resource mapping, `sbuslib.h`, and Sun fb ioctl helpers.
- Risks/study notes: mode programming is table-driven and tied to legacy monitor IDs; if OF already provides geometry the driver skips that path; functionality is intentionally minimal, with no acceleration and only video enable/disable blanking.
