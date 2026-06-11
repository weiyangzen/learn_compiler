# Research: sources/bpf-next/drivers/gpu/drm/radeon/cik_blit_shaders.h

Source group: `group-001775-db5efca7d102`
Grouped report: `Docs/researches/groups/group-001775-db5efca7d102_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/cik_blit_shaders.h`
- Defines a baked default register-state image for CIK blit operations, not shader source despite the filename; it is a packed command/register payload used to initialize graphics state for simple blits.
- `cik_default_state[]` contains literal packet headers plus register values for DB, PA_SC, VGT, CB, and related pipeline blocks; comments annotate the intended register names.
- `cik_default_size` is derived with `ARRAY_SIZE`, so includers can emit the full table without separately hardcoding its length.
- Dependency is purely compile-time: requires `u32` and `ARRAY_SIZE` from prior headers and assumes consumers know how to interpret packet headers like `0xc0066900`.
- Integration role is likely command submission/bootstrap for copy or clear paths that need a known-good minimal rendering state on CIK hardware.
- Risk: the table is opaque and hardware-specific; mistakes in literal values, packet layout, or register ordering are difficult to audit and can silently corrupt GPU state.
- Study note: compare this table with clearstate tables and `PACKET3_SET_CONTEXT_REG` conventions in register headers to understand whether values are raw PM4 payloads or a driver-private encoding.
