# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn30/dcn30_hwseq.h

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn30/dcn30_hwseq.h`
- Purpose: declaration surface for DCN3.0 hwseq-specific functionality.
- Important symbols: prototypes cover init, writeback lifecycle, MALL warmup/eligibility, color programming, AVMUTE/infoframe/DMData, power optimization, bandwidth preparation, pending-update wait, and underflow debug extraction.
- Dependencies/integration: included by `dcn30_init.c` and later generations that reuse DCN3.0 logic.
- Risks/study notes: header shows which DCN3.0 behaviors become reusable building blocks for DCN3.01/DCN3.1/DCN3.14.
