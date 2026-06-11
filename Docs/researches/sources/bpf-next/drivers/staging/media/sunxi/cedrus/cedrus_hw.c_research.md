# Research: sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_hw.c

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_hw.c`
Handles low-level hardware lifecycle: engine mode selection by source format/width, destination format register programming, IRQ completion path, watchdog reset, runtime suspend/resume, resource probing, SRAM claim, reserved memory attachment, clocks/reset, register mapping, and PM bootstrap. Integration-wise this is the shared substrate every codec relies on. Main risks are hardcoded memory-bus assumptions (`FIXME` on DDR width), reset/watchdog bluntness, and resource setup order tightly bound to Sunxi platform conventions.
