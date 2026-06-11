# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_cursor_regs.h

Source group: `group-001650-ec8ba5b75df9`
Grouped report: `Docs/researches/groups/group-001650-ec8ba5b75df9_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_cursor_regs.h`
- Purpose: MMIO register and bitfield definitions for Intel cursor control across old and new cursor hardware.
- Important symbols: `CURCNTR`, `CURBASE`, `CURPOS`, `CURSIZE`, `CUR_FBC_CTL`, `CURSURFLIVE`, cursor mode bits (`CURSOR_*`, `MCURSOR_*`), cursor watermark registers (`CUR_WM*`), DDB buffer config (`CUR_BUF_CFG`), and PSR2 selective-fetch control (`SEL_FETCH_CUR_CTL`).
- Configuration/details: distinguishes “old style” desktop 8xx cursor encoding from newer `MCURSOR_*` modes; includes field builders for position sign/magnitude, size, FBC height, and watermark fields.
- Dependencies: relies on shared register-definition macros from `intel_display_reg_defs.h`.
- Integration role: ABI-like contract between cursor software and display hardware; `intel_cursor.c` builds control words with these macros and writes them through `intel_de_*`.
- Risks: many fields are generation-specific but live in one header, so misuse outside the correct platform path would silently program wrong values.
- Study notes: read this alongside `i845_cursor_ctl*()` and `i9xx_cursor_ctl*()` to map software policy to exact register encoding.
