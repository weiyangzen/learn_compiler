# Research: sources/bpf-next/drivers/media/usb/em28xx/em28xx.h

Source group: `group-002254-f496231d44ea`
Grouped report: `Docs/researches/groups/group-002254-f496231d44ea_research.md`

## `sources/bpf-next/drivers/media/usb/em28xx/em28xx.h`
- Purpose: central shared header for the `em28xx` subsystem; defines board IDs, driver-wide constants, core structs, enums, and cross-module function declarations.
- Important symbols: `struct em28xx`, `struct em28xx_v4l2`, `struct em28xx_buffer`, `struct em28xx_usb_ctl`, `struct em28xx_board`, `struct em28xx_ops`; board ID enum-like defines; resource/mode constants; `INPUT(nr)` convenience macro.
- Dependencies/integration: this is the cohesion point for all `em28xx` extensions (audio, DVB, RC, V4L2). It exposes the shared device state each extension mutates and the helper API implemented elsewhere.
- Risks/study notes: state is broad and highly shared, with many mode flags, reference counts, work items, and per-board behaviors coexisting in one struct. The `INPUT(nr)` macro implicitly depends on a local `dev` symbol, which increases coupling and makes static reasoning harder.
