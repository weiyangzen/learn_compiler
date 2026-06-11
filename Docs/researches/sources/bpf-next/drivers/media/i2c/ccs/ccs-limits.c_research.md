# Research: sources/bpf-next/drivers/media/i2c/ccs/ccs-limits.c

Source group: `group-002132-967440d3089d`
Grouped report: `Docs/researches/groups/group-002132-967440d3089d_research.md`

## `sources/bpf-next/drivers/media/i2c/ccs/ccs-limits.c`
- Generated table mapping each logical “limit” or capability item to a register address, byte span, flags, and human-readable name.
- `ccs_limits[]` is the authoritative sequence consumed by `ccs_module_init()` and `ccs_read_all_limits()`. Entries cover frame format, gains, clocking, geometry, scaling, PHY, binning, shading, flash, PDAF, and more.
- `CCS_L_FL_SAME_REG` marks split logical views over one contiguous register region; `ccs_module_init()` uses that to compute `ccs_limit_offsets[]`.
- Dependencies: register macros come from `ccs-regs.h`; logical IDs and offsets come from `ccs-limits.h`.
- Integration role: core code rarely hardcodes capability registers directly. Instead it uses `CCS_LIM(sensor, ...)` and `CCS_LIM_AT(...)`, which resolve through this generated table and the cached `sensor->ccs_limits` blob.
- Risks/study notes: it is generated and tightly order-dependent. Reordering or manual edits would silently desynchronize `CCS_L_*` indices, offset macros, and runtime cache layout.
