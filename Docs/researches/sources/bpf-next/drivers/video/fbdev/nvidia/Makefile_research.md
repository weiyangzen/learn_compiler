# Research: sources/bpf-next/drivers/video/fbdev/nvidia/Makefile

Source group: `group-003489-6908c2cf5a43`
Grouped report: `Docs/researches/groups/group-003489-6908c2cf5a43_research.md`

## `sources/bpf-next/drivers/video/fbdev/nvidia/Makefile`
- Purpose: build composition for the `nvidiafb` driver.
- Important symbols/config: `obj-$(CONFIG_FB_NVIDIA) += nvidiafb.o`; core object list `nvidia.o nv_hw.o nv_setup.o nv_accel.o nv_of.o`; optional pieces `nv_i2c.o` under `CONFIG_FB_NVIDIA_I2C` and `nv_backlight.o` under `CONFIG_FB_NVIDIA_BACKLIGHT`.
- Dependencies: Kbuild config symbols control feature surface and which helper translation units participate in the final module/built-in object.
- Integration role: shows the driver is split into main probe/modeset code, hardware-state programming, setup/detection, acceleration, Open Firmware EDID probing, and optional I2C/backlight helpers.
- Risks: feature availability is compile-time gated, so source-level behavior changes materially with config; analysis of runtime paths must account for these optional objects and the corresponding stubs in headers.
- Study notes: use this file together with `nv_proto.h` to understand which translation unit owns which subsystem.
