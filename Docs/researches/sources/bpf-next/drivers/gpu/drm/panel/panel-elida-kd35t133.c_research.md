# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-elida-kd35t133.c

Source group: `group-001759-6a06f5016eec`
Grouped report: `Docs/researches/groups/group-001759-6a06f5016eec_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-elida-kd35t133.c`
- Purpose: driver for a small 320x480 Elida KD35T133 single-lane MIPI-DSI panel using a vendor-supplied register script.
- Important symbols/config: manufacturer command macros (`KD35T133_CMD_*`) name the private register set; `kd35t133_init_sequence()` writes gamma, power, VCOM, address mode, pixel format, frame rate, inversion, display function, and invert-mode commands; `default_mode` is the only advertised timing; panel orientation is read from DT.
- Dependencies/integration: uses two regulators (`vdd`, `iovcc`), optional reset GPIO, DSI video-burst/LPM/no-EOT/non-continuous flags, DRM backlight hookup, and standard prepare/unprepare/get_modes panel ops.
- Risks: the init sequence is opaque vendor data with little semantic validation; error cleanup after partial init just disables regulators and does not fully unwind panel state beyond that; there is no explicit `enable/disable` split, so almost all state transitions happen in `prepare/unprepare`.
- Study notes: focus on the exact reset and sleep-exit order in `kd35t133_prepare()` and on how the driver combines generic DCS commands with vendor-private ones while keeping the public DRM-facing surface minimal.
