# Research: sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_crtc2.h

Source group: `group-003487-5a8f85886551`
Grouped report: `Docs/researches/groups/group-003487-5a8f85886551_research.md`

## `sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_crtc2.h`
Purpose: internal struct definition for the secondary-head framebuffer object. Important symbols: `struct matroxfb_dh_fb_info` with embedded `fb_info`, shared-video/MMIO descriptors, `offbase/borrowed` VRAM accounting, `interlaced` flag, and 16-entry pseudo-palette. Dependencies/integration: included by CRTC2 and base-side code that stores `crtc2.info`. Risks/study notes: the structure mirrors pieces of `matrox_fb_info`, so keeping shared-memory assumptions consistent between primary and secondary heads is critical.
