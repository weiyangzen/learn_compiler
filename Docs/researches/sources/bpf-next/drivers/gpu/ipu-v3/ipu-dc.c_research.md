# Research: sources/bpf-next/drivers/gpu/ipu-v3/ipu-dc.c

Source group: `group-001848-093153e0dda6`
Grouped report: `Docs/researches/groups/group-001848-093153e0dda6_research.md`

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-dc.c`
- Implements the Display Controller microcode/event engine: DC channel allocation, display bus-format mapping, template programming, and synchronous display channel setup.
- Important pieces are `ipu_dc_init_sync()`, `dc_link_event()`, `dc_write_tmpl()`, and the `ipu_bus_format_to_map()`/`ipu_dc_map_config()` mapping logic. `ipu_dc_init()` seeds hard-coded channel defaults and the RGB/BGR/LVDS byte-lane maps.
- Integration role is the backend that turns DI timing into actual display fetch/write behavior. Risks/study notes: channel offsets and template word reservations are hard-coded; unsupported media-bus formats hit `WARN_ON` and fall through to RGB24 mapping, which would be hazardous if callers pass unexpected formats.
