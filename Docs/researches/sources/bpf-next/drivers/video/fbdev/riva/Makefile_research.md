# Research: sources/bpf-next/drivers/video/fbdev/riva/Makefile

Source group: `group-003495-ba828025cfd1`
Grouped report: `Docs/researches/groups/group-003495-ba828025cfd1_research.md`

## `sources/bpf-next/drivers/video/fbdev/riva/Makefile`
- Purpose: Build wiring for the Riva framebuffer driver objects.
- Important symbols/config:
  - `obj-$(CONFIG_FB_RIVA) += rivafb.o`
  - Composite object list: `fbdev.o`, `riva_hw.o`, `nv_driver.o`
  - Conditional I2C support: `rivafb-i2c.o` added under `CONFIG_FB_RIVA_I2C`
- Dependencies/integration:
  - Kbuild glue only; defines how the Riva fbdev module is assembled from subobjects.
  - `CONFIG_FB_RIVA` and `CONFIG_FB_RIVA_I2C` are the relevant configuration gates visible here.
- Risks:
  - No code logic here; only risk is build composition changing with config.
- Study notes:
  - Useful as an entry point for locating implementation split: fbdev front-end, hardware layer, NV-specific driver, optional I2C/DDC support.
