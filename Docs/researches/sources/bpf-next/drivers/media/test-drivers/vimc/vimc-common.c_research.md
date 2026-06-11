# Research: sources/bpf-next/drivers/media/test-drivers/vimc/vimc-common.c

Source group: `group-002235-833065531c28`
Grouped report: `Docs/researches/groups/group-002235-833065531c28_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vimc/vimc-common.c`
- Purpose: central VIMC utility layer: media-bus-to-pixelformat map, source detection, lookup helpers, link validation, and `vimc_ent_sd_register()` for standardized subdev registration/finalization.
- Risks/study notes: link validation is strict on width/height/pixelformat and conditionally on colorimetry, making this file the semantic gatekeeper for pipeline compatibility; `vimc_get_pix_format()` assumes returned mbus codes exist in the static map, so unsupported subdev formats would fail badly unless guarded upstream.
