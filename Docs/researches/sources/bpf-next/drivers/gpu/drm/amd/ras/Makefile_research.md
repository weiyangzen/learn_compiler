# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/Makefile

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/Makefile`
Purpose: top-level build orchestration for AMDGPU RAS components.

Important symbols/configuration:
- `AMD_GPU_RAS_MGR` defaults to `ras_mgr` if unset.
- Adds include paths for `rascore` and the selected manager subdir.
- `RAS_LIBS = $(AMD_GPU_RAS_MGR) rascore`, then includes each subordinate `Makefile` via `AMD_RAS`.

Dependencies:
- Requires `AMD_GPU_RAS_FULL_PATH` to be set by the surrounding build system.

Integration role:
- Lets the RAS stack be split into a reusable core (`rascore`) plus manager/front-end layer (`ras_mgr`).

Risks:
- Build depends on external make variables being populated correctly.
- Manager selection is string-based and can silently switch compiled object sets.

Study notes:
- This is a composition Makefile, not an object list itself.
