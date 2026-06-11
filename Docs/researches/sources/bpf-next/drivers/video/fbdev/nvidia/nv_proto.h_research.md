# Research: sources/bpf-next/drivers/video/fbdev/nvidia/nv_proto.h

Source group: `group-003489-6908c2cf5a43`
Grouped report: `Docs/researches/groups/group-003489-6908c2cf5a43_research.md`

## `sources/bpf-next/drivers/video/fbdev/nvidia/nv_proto.h`
- Purpose: cross-file interface contract for the NVIDIA fb driver.
- Important symbols: setup/register access prototypes, hardware-state APIs, I2C and OF probe APIs, accel exports, and compile-time backlight/I2C stubs.
- Dependencies: ties together `nv_setup.c`, `nv_hw.c`, `nv_accel.c`, `nv_i2c.c`, `nv_of.c`, and optional `nv_backlight.c`.
- Integration role: reveals subsystem ownership and config-conditional API surface; callers can use helper names without caring whether optional features compile in.
- Risks: comments mention `nvidia-i2c.c` and `nv_backlight.h` while actual filenames differ slightly; stubbed-out features change runtime capability silently when configs are off.
- Study notes: good index file for navigating the NVIDIA subtree; especially useful before reading `nvidia.c`.
