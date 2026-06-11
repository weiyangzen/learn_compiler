# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_capability.h

Source group: `group-001435-59ef1317a274`
Grouped report: `Docs/researches/groups/group-001435-59ef1317a274_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_capability.h`
- Purpose: public API for DP capability detection, link-cap computation, fallback selection, and related helpers.
- Important exports: sink-cap detection, verified/max link-cap accessors, FEC/LTTPR helpers, link-setting decision, link verification with retries, cable-ID writeback, and eDP ALPM query.
- Dependencies: only `link_service.h`, keeping the interface surface broad but lightweight.
- Integration role: this header is the main entry point for other link-management code to consume capabilities without directly dereferencing `dc_link` internals, matching the file policy comment in the `.c`.
- Risks/study notes: the interface still exposes many helpers operating directly on `dc_link`, so encapsulation is advisory rather than strict.
