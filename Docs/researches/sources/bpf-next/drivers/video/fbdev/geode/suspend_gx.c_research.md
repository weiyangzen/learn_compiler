# Research: sources/bpf-next/drivers/video/fbdev/geode/suspend_gx.c

Source group: `group-003485-c1d034407d7f`
Grouped report: `Docs/researches/groups/group-003485-c1d034407d7f_research.md`

## `sources/bpf-next/drivers/video/fbdev/geode/suspend_gx.c`
- Suspend/resume backend for Geode GX: saves MSRs/register blocks/palette, powers display logic down, restores PLL/register state, then re-enables graphics.
- Important functions are `gx_save_regs()`, `gx_set_dotpll()`, the three staged restore helpers, and the public `gx_powerdown()`/`gx_powerup()` entry points used by `gxfb_core.c`.
- Risks/study notes: restore logic deliberately omits a set of volatile/reserved registers; BLT-idle and PLL-lock waits are polling-based; the file assumes the `gxfb.h` register layout and saved-array sizes are exact.
