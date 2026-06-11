# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn42/dcn42_dccg.h

Source group: `group-001389-47103085d896`
Grouped report: `Docs/researches/groups/group-001389-47103085d896_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn42/dcn42_dccg.h`
- Purpose: DCN4.2 register/mask metadata for the deltas introduced in `dcn42_dccg.c`.
- Important symbols: `DCCG_MASK_SH_LIST_DCN42_COMMON(mask_sh)` adds fields for `OTG_ADD_DROP_PIXEL_CNTL`, dentist change mode, resync control, four LE instances, and broad root-gating coverage; `DCCG_MASK_SH_LIST_DCN42(mask_sh)` extends that with PHYE support, SYMCLKE fields, DSCCLK3, and `RESYNC_FIFO_LEVEL_ADJUST_EN`.
- Dependencies: includes `dcn401/dcn401_dccg.h`, so DCN4.2 is modeled as an extension of the DCN4.01 surface.
- Integration role: supports the mixed reuse strategy in the `.c` file, where many callbacks come from older generations but need a richer field map.
- Risks: the common and full lists repeat some root-gate fields; the macro volume makes accidental omissions or duplicates easy. The header is the only visible place exposing the new `OTG_ADD_DROP_PIXEL_CNTL` interface.
- Study notes: compare this header to `dcn401_dccg.h` to see exactly what hardware widened in DCN4.2: more LE instances, explicit add/drop register, and resync controls.
