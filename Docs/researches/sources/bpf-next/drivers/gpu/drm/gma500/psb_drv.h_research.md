# Research: sources/bpf-next/drivers/gpu/drm/gma500/psb_drv.h

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_drv.h`
- Purpose: core private header defining driver-wide constants, register helpers, per-device private state, save-state structs, GMBUS structs, chip-ops interface, and many cross-file declarations.
- Key symbols/config: `struct drm_psb_private` is the central state object; `struct psb_ops` is the per-platform vtable; `IS_PSB/IS_MRST/IS_CDV` identify families; many register/bit macros and `REG_READ/WRITE*`, `PSB_R/WVDC32`, `PSB_R/WSGX32` wrap MMIO.
- Dependencies/integration/risks: almost every file in this subset depends on it; it is the primary map for understanding ownership and platform split. Study note: many fields are optional or chip-specific, so tracing which `psb_ops` hook populates which field is essential.
