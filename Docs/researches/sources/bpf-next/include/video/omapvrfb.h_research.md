# Research: sources/bpf-next/include/video/omapvrfb.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/omapvrfb.h`
Purpose: API wrapper for the OMAP VRFB rotation engine. Important symbols are `OMAP_VRFB_LINE_LEN`, `struct vrfb` (context ID, four rotated mappings, geometry, bytes-per-pixel, YUV mode), and the CONFIG_OMAP2_VRFB real APIs versus stub fallbacks. Integration role is rotated view mapping for framebuffer users without moving pixel data; risks are deceptively successful stubs when VRFB is disabled and the need to run size/alignment helpers before setup/map operations. Study note: `omap_vrfb_supported()` is the critical guard because many fallback functions return zero-like success values.
