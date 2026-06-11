# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/aux_engine.h

Source group: `group-001431-3c223e11ae97`
Grouped report: `Docs/researches/groups/group-001431-3c223e11ae97_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/aux_engine.h`
- Low-level AUX/I2C-over-AUX engine abstraction for DDC/DPCD transactions.
- Important types are transaction request/payload/status enums, `struct aux_engine`, read/write command contexts with retry accounting, and `aux_engine_funcs` for acquire/configure/submit/reply/status/release flows.
- Integration/risk notes: sits under DDC services and link management. Risks are retry-state complexity, HPD disconnect races, mixed AUX vs I2C address-space semantics, and many failure modes that higher layers must map correctly.
