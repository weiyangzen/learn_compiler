# Research: sources/bpf-next/include/uapi/linux/radeonfb.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/radeonfb.h`
- Purpose/integration: tiny framebuffer ioctl header for Radeon mirror-state control.
- Key symbols/deps: depends on `asm/ioctl.h` and `linux/types.h`; exposes display flags `ATY_RADEON_LCD_ON` / `ATY_RADEON_CRT_ON` and ioctls `FBIO_RADEON_GET_MIRROR` / `SET_MIRROR`.
- Risks/study notes: uses `size_t` as ioctl payload type, so 32/64-bit ABI details matter; otherwise the surface is minimal.
