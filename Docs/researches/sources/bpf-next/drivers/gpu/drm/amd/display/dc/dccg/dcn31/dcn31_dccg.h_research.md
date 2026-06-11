# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn31/dcn31_dccg.h

Source group: `group-001389-47103085d896`
Grouped report: `Docs/researches/groups/group-001389-47103085d896_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn31/dcn31_dccg.h`
- Purpose: DCN3.1 register-list and mask/shift declaration layer for the DCCG block, plus the public prototypes for the DCN3.1 implementation.
- Important symbols: `DCCG_REG_LIST_DCN31()` enumerates required MMIO registers; `DCCG_MASK_SH_LIST_DCN31(mask_sh)` maps logical field names to generated shift/mask metadata; prototypes expose DTO, symclk, dpstreamclk, DSC, init, and register-dump entry points.
- Dependencies: extends `dcn30/dcn30_dccg.h`, so DCN3.1 is additive over earlier DCCG register layouts rather than standalone.
- Integration role: used by ASIC resource-definition code to instantiate `dccg_registers`, `dccg_shift`, and `dccg_mask` tables that back the `REG()`/`FN()` macros in the `.c` file.
- Risks: the macros are broad and order-sensitive; if register-field coverage diverges from hardware, the implementation will silently program wrong bits. This header also fixes the visible surface area of `dccg31_read_reg_state()`.
- Study notes: compare this file against later headers to see which generations add root-gating fields, extra DSC instances, or different DP stream source fields.
