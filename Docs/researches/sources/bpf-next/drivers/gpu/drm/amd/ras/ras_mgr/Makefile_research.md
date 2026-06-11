# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/Makefile

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/Makefile`
Purpose: object list for the AMDGPU-specific RAS manager layer.

Important symbols/configuration:
- `RAS_MGR_FILES` includes system-facing manager, command, process, EEPROM I2C, MP1, NBIO, and VF support objects.
- Appends prefixed paths into `AMD_GPU_RAS_FILES`.

Dependencies:
- Consumed by the parent RAS `Makefile`.

Integration role:
- Defines the concrete front-end compiled on top of `rascore`.

Risks:
- File ordering can matter for readability but not usually for Kbuild linkage; missing objects here would silently drop features.

Study notes:
- Manager layer spans both physical and SR-IOV paths.
