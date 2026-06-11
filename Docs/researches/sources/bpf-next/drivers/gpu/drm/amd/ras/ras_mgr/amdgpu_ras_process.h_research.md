# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_process.h

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_process.h`
Purpose: header exposing AMDGPU-side RAS processing helpers.

Important symbols/configuration:
- Declares init/fini, interrupt handlers, process begin/end, and reset hooks.

Dependencies:
- Includes rascore `ras_process.h` plus manager header.

Integration role:
- Shared interface between manager core and system notifier paths.

Risks:
- Circular include sensitivity exists because it includes `amdgpu_ras_mgr.h` while that header also includes this one.

Study notes:
- Only API surface; all logic is in the `.c`.
