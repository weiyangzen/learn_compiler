# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hpd_regs.h

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hpd_regs.h`
Shared HPD register-table macro layer. Important pieces are the `ONE_MORE_*` indirection that converts 0-based array IDs into 1-based legacy HPD GPIO bit names, `HPD_REG_LIST`, `HPD_MASK_SH_LIST`, and the `hpd_registers`/`hpd_sh_mask` structs. Integration is via factory files that provide `REGI`/`SF_HPD`; the main study point is that newer backends like DCN4.2 override these macros because the old `DC_GPIO_HPD_*` registers disappeared.
