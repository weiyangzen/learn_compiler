# Research: sources/bpf-next/drivers/video/fbdev/savage/savagefb_accel.c

Source group: `group-003497-aafdcad2e3ec`
Grouped report: `Docs/researches/groups/group-003497-aafdcad2e3ec_research.md`

## `sources/bpf-next/drivers/video/fbdev/savage/savagefb_accel.c`
- Purpose: optional hardware-accelerated fbdev drawing backend for Savage using the BCI command interface.
- Important logic: `savagefb_sync()` waits for engine idle, `savagefb_copyarea()` handles overlap direction before issuing blit commands, `savagefb_fillrect()` converts logical colors to hardware colors, and `savagefb_imageblit()` accelerates only 1bpp source images while otherwise falling back to `cfb_imageblit()`.
- Dependencies/integration/risk: depends on `SavageWaitIdle`/`SavageWaitFifo` function pointers and BCI macros defined in `savagefb.h`, and is only wired when `CONFIG_FB_SAVAGE_ACCEL` is enabled. Risks are minimal validation of engine limits, clipping/width rounding in mono image blits, and reliance on pseudo-palette correctness for truecolor paths.
