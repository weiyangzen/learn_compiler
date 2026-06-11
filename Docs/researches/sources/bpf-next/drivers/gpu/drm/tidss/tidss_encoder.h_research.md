# Research: sources/bpf-next/drivers/gpu/drm/tidss/tidss_encoder.h

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_encoder.h`
- Purpose: encoder factory declaration.
- Important symbols/config: `tidss_encoder_create()` is the only exported API.
- Dependencies/integration: used by `tidss_kms.c` when constructing per-pipe encoder chains.
- Risks/study notes: minimal API surface; all encoder behavior lives in the `.c` file.
