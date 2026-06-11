# Research: sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus.c

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus.c`
Main platform driver and userspace-facing V4L2 device setup for Cedrus: control validation/registration, file open/release, request validation, mem2mem/media-device registration, DT variant matching, and runtime PM binding. Important symbols are `cedrus_controls[]`, `cedrus_try_ctrl`, SoC `cedrus_variant` capability bitmasks, and `cedrus_dt_match`; dependencies include V4L2 requests, mem2mem, media controller, and `cedrus_hw_*`. Main risks are capability-dependent control exposure complexity, buffer/request validation relying on exactly one request buffer, and variant tables being the sole source of codec/bit-depth feature truth.
