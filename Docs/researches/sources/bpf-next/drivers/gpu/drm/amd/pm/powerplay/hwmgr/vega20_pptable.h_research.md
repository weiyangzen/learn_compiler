# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_pptable.h

Source group: `group-001591-1b184c170978`
Grouped report: `Docs/researches/groups/group-001591-1b184c170978_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_pptable.h`
Purpose: packed VBIOS PowerPlay table definition for Vega20, including embedded SMU PPTable payload and OD8 descriptors.

Important symbols/configuration:
- `ATOM_Vega20_POWERPLAYTABLE` is the top-level packed layout read from AtomBIOS.
- `ATOM_VEGA20_OVERDRIVE8_RECORD` carries OD feature flags and min/max setting bounds.
- `ATOM_VEGA20_POWER_SAVING_CLOCK_RECORD` exposes per-clock power-saving min/max values.
- `ATOM_VEGA20_PP_PLATFORM_CAP_*` bit flags feed platform capability setup.
- `ATOM_VEGA20_ODFEATURE_*`, `ATOM_VEGA20_ODSETTING_*`, and `ATOM_VEGA20_PPCLOCK_*` define VBIOS-facing indices.

Dependencies:
- Uses AtomBIOS scalar types and `PPTable_t`.
- Packed layout is ABI-sensitive.

Integration role:
- Consumed by `vega20_processpptables.c` to validate VBIOS format, copy OD ranges, platform caps, fan/power defaults, and the embedded `smcPPTable`.

Risks:
- Packed structs and version constants are firmware ABI contracts; any mismatch corrupts parsed data.
- OD feature and setting counts are bounded in parser code, but incorrect table revisions would still reject initialization.

Study notes:
- Compare OD feature/setting enums here with the driver’s internal OD8 enums in `vega20_hwmgr.h`; they are related but not identical.
