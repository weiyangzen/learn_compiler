# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9805.c

Source group: `group-001760-bef327741dfd`
Grouped report: `Docs/researches/groups/group-001760-bef327741dfd_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9805.c`
- Purpose: MIPI-DSI panel driver for ILI9805 panels with descriptor-driven instruction arrays.
- Important symbols: `struct ili9805_instr` stores an arbitrary DCS write buffer plus optional delay; `ILI9805_INSTR()` macro builds static command entries; `struct ili9805_desc` binds init script, mode, and physical size.
- Configuration/data: two descriptors (`gpm1780a0_desc`, `tm041xdhg01_desc`) each provide a fixed timing and a long init script. Probe hardcodes 2 DSI lanes and a video-sync-pulse/LPM/non-continuous/no-EOT transport setup.
- Dependencies: regulators `dvdd`/`avdd`, reset GPIO, DRM panel core, MIPI DSI DCS helpers, DT backlight lookup.
- Integration role: typical table-driven panel driver where activation iterates `desc->init[]`, then sends generic sleep-out/display-on. Descriptor sizes are separate from mode structs rather than copied into the mode.
- Risks: `activate()` uses raw `mipi_dsi_dcs_write_buffer()` for all script entries, so command semantics are opaque to helpers. `unprepare()` ignores return from `ili9805_deactivate()`. Physical dimensions live in `desc`, but `get_modes()` populates connector sizes from the duplicated mode; if mode width/height are unset, descriptor size is unused in visible code.
- Study notes: this is a clean example of converting vendor init tables into data instead of handwritten per-panel init functions.
