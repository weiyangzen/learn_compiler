# Research: sources/bpf-next/drivers/video/nomodeset.c

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/video/nomodeset.c`
- Purpose: global boot-parameter switch disabling kernel modesetting beyond firmware/system framebuffers.
- Important symbols/config: static `video_nomodeset`; exported `video_firmware_drivers_only()`; boot param handler `disable_modeset()` registered with `__setup("nomodeset", ...)`.
- Dependencies: callers include `<video/nomodeset.h>` and consult the exported boolean accessor.
- Integration role: central policy bit that display drivers can check before enabling native modesetting.
- Risks: global one-way setting with no per-device nuance; message indicates only firmware fb remains available.
- Study notes: this file is purely policy plumbing, not a driver.
