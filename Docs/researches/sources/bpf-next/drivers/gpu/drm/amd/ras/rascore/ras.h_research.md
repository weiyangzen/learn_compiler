# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras.h

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras.h`
Purpose: central rascore public header defining IDs, config structs, callback vtables, core context, and API surface.

Important symbols/configuration:
- Core enums define block IDs, error types, seqno types/FIFOs, notify events, GPU status flags, firmware EEPROM commands.
- Callback tables: `ras_mp1_sys_func`, `ras_eeprom_sys_func`, `ras_nbio_sys_func`, `ras_psp_sys_func`, `ras_sys_func`.
- `ras_core_config` collects IP versions, support flags, system callbacks, and per-subsystem configs.
- `ras_core_context` aggregates all rascore submodules plus state like seqno FIFOs, `ras_core_enabled`, firmware features.
- Declares nearly all rascore entrypoints and helpers.

Dependencies:
- Pulls in every major rascore sub-header plus `ras_sys.h`.

Integration role:
- This is the internal ABI between rascore modules and between rascore and the AMDGPU manager layer.

Risks:
- Very broad include surface; changes propagate widely.
- `ras_core_context` is large and stateful, so initialization ordering matters.

Study notes:
- The design is modular via callback tables, but the central context remains monolithic.
