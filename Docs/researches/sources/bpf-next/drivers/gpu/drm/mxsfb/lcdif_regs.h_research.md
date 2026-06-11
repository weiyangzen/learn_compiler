# Research: sources/bpf-next/drivers/gpu/drm/mxsfb/lcdif_regs.h

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/mxsfb/lcdif_regs.h`
- Purpose: Register offsets, bit masks, and field helpers for LCDIFv3 hardware programming.
- Important symbols/config: Defines V8 register map (`LCDC_V8_*`), control/status bits, format encodings (`CTRLDESCL0_5_BPP_*`, YUV ordering), CSC coefficient packing macros, panic threshold masks, and mode size limits.
- Dependencies/integration: Used heavily by `lcdif_drv.c` and `lcdif_kms.c`; this is the ABI layer between readable driver code and MMIO programming.
- Risks/study notes: Contains both older LCDIF-style macros and V8-specific ones in one header; correctness depends on using only the V8 subset in `lcdif_*` code.
