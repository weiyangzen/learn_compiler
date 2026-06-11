# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_virtual.c

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_virtual.c`
- Purpose: no-op HWSS backend for virtual links.
- Important symbols: `virtual_setup_stream_encoder`, `virtual_setup_stream_attribute`, `virtual_reset_stream_encoder`, and `virtual_link_hwss`.
- Dependencies: only depends on `link_hwss_virtual.h`; all functions discard arguments.
- Integration role: provides a safe placeholder `link_hwss` where no physical link programming is required.
- Risks: because it is intentionally empty, any caller expecting side effects must not route real hardware paths here.
- Study notes: useful as a baseline for understanding which callbacks are truly mandatory in `struct link_hwss`.
