# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dpcd.h

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dpcd.h`
- Purpose: declares the core DPCD access wrappers used by the link stack.
- Key symbols: `core_link_read_dpcd()`, `core_link_write_dpcd()`.
- Dependencies: `link_service.h`, `dpcd_defs.h`.
- Integration/risk/study notes: tiny API surface, but it is the abstraction boundary all protocol files above rely on for partition-safe DPCD access.
