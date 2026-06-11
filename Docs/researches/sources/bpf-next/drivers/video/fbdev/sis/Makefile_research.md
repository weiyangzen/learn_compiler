# Research: sources/bpf-next/drivers/video/fbdev/sis/Makefile

Source group: `group-003498-f78286380600`
Grouped report: `Docs/researches/groups/group-003498-f78286380600_research.md`

## `sources/bpf-next/drivers/video/fbdev/sis/Makefile`
- Purpose: Kbuild manifest for the SiS framebuffer driver.
- Important symbols/config:
  - `obj-$(CONFIG_FB_SIS) += sisfb.o`
  - `sisfb-objs := sis_main.o sis_accel.o init.o init301.o initextlfb.o`
- Dependencies: build depends on `CONFIG_FB_SIS`; the final `sisfb.o` is a composite object from the listed implementation files.
- Integration role: this is the build-time entry point for the SiS fbdev driver; the large timing headers above are consumed indirectly through these object files, not compiled standalone.
- Risks:
  - Object ordering is fixed here; if initialization code depends on specific translation-unit contents or static data placement, changes should be conservative.
  - No separate object for the timing tables means those headers are tightly coupled to the C files that include them.
- Study notes: when tracing SiS behavior, start from the object list here to find the actual control-flow files (`init*.c`, `sis_main.c`) that consume the table headers.
