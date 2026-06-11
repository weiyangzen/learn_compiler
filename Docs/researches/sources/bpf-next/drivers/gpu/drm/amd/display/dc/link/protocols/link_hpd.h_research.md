# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_hpd.h

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_hpd.h`
- Purpose: declarations for HPD wrappers and filter helpers.
- Key symbols: `program_hpd_filter()`, `dpia_query_hpd_status()`, `link_get_hpd_state()`, `link_enable_hpd_filter()`, `get_hpd_line()`.
- Dependencies: `link_service.h`.
- Integration/risk/study notes: note that `dpia_query_hpd_status()` is declared here but not defined in the provided subset, so HPD handling spans files outside this prompt.
