# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_ipp.h

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_ipp.h`
Header describes IPP register lists for DCN10/DCN20/DCN201, field mappings, and the `dcn10_ipp` container with cached cursor attributes. It is the main ABI layer for cursor/color-format register programming and exposes both DCN10 and DCN20 constructors. Risks/study notes: there are visible naming oddities like `CURSOR_SETTINS`, which may mirror HW header names but are worth treating carefully during refactors.
