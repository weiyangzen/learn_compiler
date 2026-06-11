# Research: sources/bpf-next/drivers/video/fbdev/i810/Makefile

Source group: `group-003485-c1d034407d7f`
Grouped report: `Docs/researches/groups/group-003485-c1d034407d7f_research.md`

## `sources/bpf-next/drivers/video/fbdev/i810/Makefile`
- Build manifest for the Intel 810/815 fbdev driver; always builds `i810_main.o` and `i810_accel.o`, then selects either `i810_gtf.o` or `i810_dvt.o` based on `CONFIG_FB_I810_GTF`.
- `CONFIG_FB_I810_I2C` conditionally adds `i810-i2c.o`, so EDID/DDC support is a build-time optional feature rather than unconditional core logic.
- Integration role: this file explains the source-level split of timing generation vs acceleration vs optional I2C support, which matters when tracing symbol origins across the i810 subset.
