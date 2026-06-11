# Research: sources/bpf-next/drivers/gpu/drm/mxsfb/mxsfb_regs.h

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/mxsfb/mxsfb_regs.h`
- Purpose: Register and bitfield header for older MXSFB hardware generations.
- Important symbols/config: Defines classic LCDIF register offsets (`LCDC_CTRL`, `CTRL1`, `VDCTRL*`, buffer registers, overlay registers), control bits for bus width/word length/run/reset, IRQ bits, overlay format/alpha controls, and min/max resolution limits.
- Dependencies/integration: Used by both legacy MXSFB source files; `mxsfb_devdata` selects which offsets (`V3` vs `V4`) are meaningful at runtime.
- Risks/study notes: Offset aliasing is significant (`0x20` is `LCDC_V3_TRANSFER_COUNT` or `LCDC_V4_CTRL2` depending on IP), so mixing the wrong `devdata` with hardware would corrupt programming badly.
