# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_virtual.h

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_virtual.h`
- Purpose: declarations for the virtual/no-op HWSS.
- Important symbols: virtual setup/reset functions and `get_virtual_link_hwss`.
- Dependencies: includes `core_types.h`.
- Integration role: lets other code reuse the trivial virtual callbacks directly, not just via the singleton.
- Risks: minimal; it is a thin header around stubs.
- Study notes: HPO FRL reuses these virtual callbacks for parts of its implementation.
