# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn303/dcn303_hwseq.h

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn303/dcn303_hwseq.h`
- Purpose: declares the DCN3.03 no-op power-gating API surface.
- Important symbols: prototypes for DPP/HUBP/DSC PG control and plane PG enable.
- Dependencies/integration: used by `dcn303_init.c`.
- Risks/study notes: header exists to preserve interface compatibility even though implementations are stubs.
