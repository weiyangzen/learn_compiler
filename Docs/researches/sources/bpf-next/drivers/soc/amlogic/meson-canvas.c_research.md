# Research: sources/bpf-next/drivers/soc/amlogic/meson-canvas.c

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/amlogic/meson-canvas.c`
- Purpose: driver for the Amlogic canvas LUT hardware used to describe framebuffer-like memory layouts.
- Important symbols: `struct meson_canvas`; exported API `meson_canvas_get()`, `meson_canvas_alloc()`, `meson_canvas_config()`, `meson_canvas_free()`; register programming via `DMC_CAV_LUT_*`.
- Dependencies/config: platform/of device, MMIO access, consumers referencing the `"amlogic,canvas"` phandle, optional endianness support from match data.
- Integration role: acts as a shared resource allocator/configurator for other display/media drivers rather than exposing a userspace interface.
- Risks: no range check on `canvas_index` in public helpers; ownership is tracked only by a `used[]` bitmap, so consumers must pair alloc/free correctly.
- Study notes: configuration writes width/stride/address in shifted units of 8 bytes and forces a readback flush after programming the LUT entry.
