# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-sony-tulip-truly-nt35521.c

Source group: `group-001766-ee554137a3d6`
Grouped report: `Docs/researches/groups/group-001766-ee554137a3d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-sony-tulip-truly-nt35521.c`
- Purpose: DSI DRM panel driver for the Sony Tulip Truly NT35521 panel, with GPIO-controlled backlight plus DCS brightness control.
- Important symbols/configuration: `struct truly_nt35521` carries two supplies (`positive5`, `negative5`), `reset_gpio`, `blen_gpio`, and a DSI-attached backlight. `nt35521_switch_page()` wraps the controller’s page-switch command.
- Core behavior: `truly_nt35521_on()` is a long generated vendor sequence spanning multiple command pages, followed by exit sleep, display on, and a final `0x53` write. `prepare()` enables regulators, runs `truly_nt35521_reset()`, then executes the init sequence; `enable()/disable()` only toggle the backlight GPIO.
- Dependencies/integration: MIPI DSI video mode with several mode flags (`VIDEO_BURST`, `VIDEO_HSE`, `NO_EOT_PACKET`, `CLOCK_NON_CONTINUOUS`), DRM panel backlight object created locally, and standard DSI brightness get/set hooks.
- Backlight model: logical brightness uses DCS brightness commands, but panel visibility is also gated by a dedicated `backlight` GPIO.
- Risks/study notes: reset helper writes the reset GPIO high twice before pulling it low, so the exact pulse semantics are worth validating against hardware intent; the init sequence is almost entirely opaque vendor register programming; enable/disable only affect backlight, while panel sleep/display state lives in prepare/unprepare.
