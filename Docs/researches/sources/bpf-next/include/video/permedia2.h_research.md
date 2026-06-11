# Research: sources/bpf-next/include/video/permedia2.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/permedia2.h`
Purpose: register and field definitions for Permedia2/Permedia2v framebuffer support. Important content includes control/video/RAMDAC/core-engine register addresses, RAMDAC indexed registers, many format and mode field macros, `PM2TAG()`, hardware limits, and `pm2type_t` for chip variant selection. Integration is direct low-level programming of timing, framebuffer, and engine state; risks are address-space density, closely named v/v2v register blocks, and macros that encode hardware limits without validation. Study note: the visible organization already separates control, video, RAMDAC, and core-engine regions, which is the right reading strategy.
