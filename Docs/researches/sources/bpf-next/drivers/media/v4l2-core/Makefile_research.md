# Research: sources/bpf-next/drivers/media/v4l2-core/Makefile

Source group: `group-002270-5c21896a6431`
Grouped report: `Docs/researches/groups/group-002270-5c21896a6431_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/Makefile`
Purpose: assembles the V4L2 core objects and conditionally includes helper modules. Important configuration wiring is `videodev-objs` for the main core library plus conditional additions for `CONFIG_COMPAT`, `CONFIG_MEDIA_CONTROLLER`, `CONFIG_SPI`, `CONFIG_TRACEPOINTS`, and `CONFIG_VIDEO_V4L2_I2C`; separate `obj-*` entries build async, CCI, codec helpers, mem2mem, tuner, and `videodev.o`. Dependencies are direct Kconfig-to-object mappings, with extra include paths for DVB frontend and tuner headers. Integration role: this file makes `tuner-core.c`, `v4l2-async.c`, `v4l2-cci.c`, and `v4l2-common.c` available as either part of `videodev` or standalone helper modules depending on config. Study note: the comments enforce alphabetical maintenance for conditional object lists, which matters for low-noise kernel build diffs.
