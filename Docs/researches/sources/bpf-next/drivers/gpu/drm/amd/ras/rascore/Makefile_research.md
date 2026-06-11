# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/Makefile

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/Makefile`
Purpose: object list for the reusable rascore subsystem.

Important symbols/configuration:
- `RAS_CORE_FILES` enumerates core modules: core, MP1, ACA, EEPROM, UMC, command, GFX, process, NBIO, logging, CPER, PSP, firmware EEPROM.
- Appends fully prefixed paths into `AMD_GPU_RAS_FILES`.

Dependencies:
- Included from the higher-level RAS build.

Integration role:
- Defines the generic portion of unified RAS, independent of AMDGPU manager glue.

Risks:
- Build completeness is driven entirely by this list.

Study notes:
- rascore is sizable and spans error collection, persistence, translation, and reporting.
