# Research: sources/bpf-next/drivers/gpu/drm/exynos/regs-decon7.h

Source group: `group-001640-066a975c778d`
Grouped report: `Docs/researches/groups/group-001640-066a975c778d_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/regs-decon7.h`
- Purpose: register/bitfield header for DECON7-class display controllers.
- Important symbols: register offsets for `VIDCON*`, `WINCON`, shadow protection, OSD geometry, blending (`BLENDE`/`BLENDCON`), interrupts, timing, CRC, and update control; many helper macros encode x/y limits and shifts.
- Integration role: encapsulates DECON7-specific programming model distinct from `regs-decon5433.h`, especially around OSD windows and timing registers.
- Risks/study notes: macro surface contains at least one suspicious typo, `VIDW_BLKSIZE(win)` referencing `_win`; naming around `VIDINTCON1_*` bits for `VIDINTCON2/3` is easy to misread; callers must manage register-family differences carefully.
