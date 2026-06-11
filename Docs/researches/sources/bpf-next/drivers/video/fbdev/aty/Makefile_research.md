# Research: sources/bpf-next/drivers/video/fbdev/aty/Makefile

Source group: `group-003478-4cbebe414315`
Grouped report: `Docs/researches/groups/group-003478-4cbebe414315_research.md`

## `sources/bpf-next/drivers/video/fbdev/aty/Makefile`
- Purpose: Kbuild composition for ATI fbdev drivers.
- Key symbols/config: `CONFIG_FB_ATY`, `CONFIG_FB_ATY128`, and `CONFIG_FB_RADEON` gate `atyfb`, `aty128fb`, and `radeonfb`; sub-object lists split Mach64 variants and optional Radeon I2C/backlight pieces.
- Dependencies/integration: defines which source units become each final module/object.
- Risks/study notes: minimal logic, but `atyfb-y`/`atyfb-objs` indirection matters when tracking where shared Mach64 code comes from.
