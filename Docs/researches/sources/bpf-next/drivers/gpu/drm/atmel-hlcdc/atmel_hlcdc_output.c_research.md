# Research: sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/atmel_hlcdc_output.c

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/atmel_hlcdc_output.c`
- Purpose: discovers OF graph endpoints, derives bus formats, allocates simple encoders, and attaches downstream bridges.
- Important symbols: `struct atmel_hlcdc_rgb_output` caches `bus_fmt`; `atmel_hlcdc_of_bus_fmt()` maps `bus-width` values 12/16/18/24 to media bus formats; `atmel_hlcdc_create_outputs()` scans endpoints and attaches bridges.
- Dependencies: OF graph APIs, DRM bridge/of/simple KMS helpers, `atmel_hlcdc_dc.h`.
- Integration role: converts DT topology into DRM encoder+bridge chains consumable by the CRTC output-mode selection logic.
- Risks: only `bus-width` is parsed, so richer bus-format distinctions are not represented; endpoint scan heuristic continues through sparse indices and treats `-ENODEV` specially.
- Study notes: the encoder type is `DRM_MODE_ENCODER_NONE`; real signaling is inferred from the attached bridge and stored bus format.
