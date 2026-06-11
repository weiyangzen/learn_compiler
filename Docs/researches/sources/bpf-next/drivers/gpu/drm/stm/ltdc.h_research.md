# Research: sources/bpf-next/drivers/gpu/drm/stm/ltdc.h

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/stm/ltdc.h`
- Purpose: shared LTDC type definitions and external function declarations.
- Important symbols: `struct ltdc_caps`, `struct ltdc_device`, `struct ltdc_plat_data`, `LTDC_MAX_LAYER`, and PM/load entry points.
- Dependencies: kernel scalar types plus external DRM/clk/regmap types through consumers.
- Integration role: header binds together `drv.c` and `ltdc.c`, especially via `dev_private` storage and SoC match data (`pad_max_freq_hz`).
- Risks: `struct ltdc_caps` mixes hardware properties, software feature flags, and policy limits; changes must stay synchronized with register tables in `ltdc.c`.
- Study notes: the device state tracks IRQ counters, runtime suspend state, CRC control, and per-plane FPS counters used by debug state printing.
