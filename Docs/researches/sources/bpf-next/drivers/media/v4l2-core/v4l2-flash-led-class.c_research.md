# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-flash-led-class.c

Source group: `group-002272-7d3d09e22b14`
Grouped report: `Docs/researches/groups/group-002272-7d3d09e22b14_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-flash-led-class.c`
- Purpose: adapter layer that exposes LED flash-class devices as V4L2 flash subdevs with standard V4L2 controls and async registration.
- Important symbols: conversion helpers `__intensity_to_led_brightness()` / `__led_brightness_to_intensity()`, control ops `v4l2_flash_g_volatile_ctrl()` / `v4l2_flash_s_ctrl()`, `v4l2_flash_init_controls()`, `__sync_device_with_v4l2_controls()`, `v4l2_flash_init()`, `v4l2_flash_indicator_init()`, `v4l2_flash_release()`.
- Dependencies: LED flash class API, V4L2 control framework, media entities, async subdev registration, firmware-node handles, and subdev internal open/close hooks.
- Integration role: camera/flash drivers can register a flash or indicator LED once and get a standard V4L2 control surface plus a `MEDIA_ENT_F_FLASH` entity.
- Risks: mode-dependent behavior is easy to misread: torch brightness writes are ignored unless torch mode is active, and software strobe commands return `-EBUSY` outside flash/software-strobe mode. Open/close also temporarily disable sysfs/LED triggers for exclusive V4L2 control.
- Study notes: `ctrls[]` only stores controls up to `STROBE_SOURCE`; read-only status/fault controls are created but not indexed there, so follow the handler rather than the array if extending behavior.
