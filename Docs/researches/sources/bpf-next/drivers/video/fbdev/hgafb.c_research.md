# Research: sources/bpf-next/drivers/video/fbdev/hgafb.c

Source group: `group-003485-c1d034407d7f`
Grouped report: `Docs/researches/groups/group-003485-c1d034407d7f_research.md`

## `sources/bpf-next/drivers/video/fbdev/hgafb.c`
- Legacy Hercules Graphics Adapter fbdev driver with global single-device state; handles hardware detection, mode switching between text/graphics, y-panning, blanking, and software fill/copy/image ops on mapped mono VRAM.
- Important symbols are the HGA register constants, `hga_card_detect()`, `hga_txt_mode()`, `hga_gfx_mode()`, `HGA_ROWADDR()`, and the fb ops that manually operate on interleaved Hercules memory layout.
- Risks/study notes: `hgafb_fillrect()` has an obvious broken `ROP_XOR` path that only flips one byte per row; copy/blit helpers use generic memory ops on `__iomem` pointers; the whole driver is singleton/global, so it is not structured for multiple adapters or clean separation of state.
