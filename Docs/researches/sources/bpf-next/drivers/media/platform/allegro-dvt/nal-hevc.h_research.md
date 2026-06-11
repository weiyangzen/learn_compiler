# Research: sources/bpf-next/drivers/media/platform/allegro-dvt/nal-hevc.h

Source group: `group-002178-e6c32a8b4adf`
Grouped report: `Docs/researches/groups/group-002178-e6c32a8b4adf_research.md`

## `sources/bpf-next/drivers/media/platform/allegro-dvt/nal-hevc.h`
- Declares HEVC syntax structs for profile-tier-level, VPS, SPS, PPS, VUI, HRD, plus inline V4L2-to-HEVC mapping helpers.
- Important helpers are `nal_hevc_profile()`, `nal_hevc_tier()`, `nal_hevc_level()`, and colorimetry mapping functions used when `allegro-core.c` builds VPS/SPS/PPS.
- Integration role: the schema/API layer shared by the HEVC RBSP codec and the Allegro encoder driver.
- Study note: array sizes and some nested fields are intentionally constrained to the subset the driver emits/parses; this is not a general-purpose HEVC metadata library.
