# Research: sources/bpf-next/include/video/mmp_disp.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/mmp_disp.h`
Purpose: public mini-framework for Marvell MMP display paths, overlays, and panels. Important symbols are the pixel-format enum plus `pixfmt_to_stride()`, runtime structs (`mmp_win`, `mmp_addr`, `mmp_mode`, `mmp_overlay`, `mmp_panel`, `mmp_path`), ops tables for overlays and paths, helper wrappers, registration APIs, and platform-data structs for buffer drivers, path configs, and panel configs. Dependencies include kernel thread/device/list/mutex infrastructure; integration is registration-by-name between controller paths and panels with overlay slots hanging off each path; risks are flexible-array sizing via `overlay_num`, wrappers that silently return `0`/`NULL`, and callback validity being enforced only by convention. Study note: trace registration and object matching first, then per-overlay state mutation.
