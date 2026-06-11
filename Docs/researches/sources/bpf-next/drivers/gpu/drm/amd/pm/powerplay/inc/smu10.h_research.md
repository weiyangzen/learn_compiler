# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu10.h

Source group: `group-001592-4277573ad9c5`
Grouped report: `Docs/researches/groups/group-001592-4277573ad9c5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu10.h`
- Purpose: SMU10-era firmware interface constants for feature bits, workload bits, firmware status, and table IDs.
- Important symbols: `FEATURE_*_BIT/MASK`, `WORKLOAD_PPLIB_*`, `FwStatus_t`, and `TABLE_*`.
- Dependencies: none explicit here, but these constants are consumed by SMU10 PM logic and table-transfer code.
- Integration role: documents how firmware exposes feature status through MP1 scratch registers and how driver-visible tables are numbered.
- Risks: most masks use `(1 << bit)`, which is only safe for bits below 32; this header defines feature bits up to 63, so high-bit masks here are logically width-limited unless callers widen them manually. `ENABLE_DEBUG_FEATURES` is globally defined by inclusion, which may have broad compile-time effects.
