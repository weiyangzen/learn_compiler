# Research: sources/bpf-next/drivers/video/fbdev/wm8505fb_regs.h

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/video/fbdev/wm8505fb_regs.h`
- Purpose: register map header for the WM8505 GOVR display block.
- Important symbols/config: offsets for framebuffer base (`WMT_GOVR_FBADDR`), panning (`XPAN/YPAN`), timing generator and timing fields, colorspace, contrast, DVO setup, and register-update control.
- Dependencies: included by `wm8505fb.c`; values are used directly in `writel()` calls.
- Integration role: centralizes hardware ABI offsets so driver code can remain readable.
- Risks: comments note incomplete hardware understanding and reserved/SoC-specific bits; incorrect offsets or bit assumptions would directly corrupt display programming.
- Study notes: `WMT_GOVR_COLORSPACE`/`COLORSPACE1` and timing registers are the most active fields in the visible driver.
