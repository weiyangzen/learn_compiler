# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_mem_input.c

Source group: `group-001391-3c7e0459a6bb`
Grouped report: `Docs/researches/groups/group-001391-3c7e0459a6bb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_mem_input.c`
- Purpose: memory-input implementation for programming graphics surface layout, VM/PTE behavior, flips, DMIF allocation, and watermarking across DCE generations.
- Important symbols: `pte_settings` lookup table, format/tiling classifiers `get_mi_bpp` and `get_mi_tiling`, watermark helpers, `program_tiling`, `program_grph_pixel_format`, `dce_mi_program_surface_flip_and_addr`, and constructor families `dce_mem_input_construct` / `dce112_...` / `dce120_...`.
- Dependencies/integration: built on `dce_mem_input.h`, `reg_helper.h`, `basics/conversion.h`, and generic `mem_input` callbacks. The `mem_input_funcs` tables are the integration point used by the display pipe.
- Generation split: DCE6 omits HW rotation and some watermark registers; DCE11.2/DCE12 add more watermark slots and urgent-level/stutter-entry programming. Capability detection is partly runtime via `masks->...` presence, not only compile-time.
- Risks: `get_dmif_switch_time_us` has `if (!h_total || v_total || !pix_clk_khz)`, which makes the fallback path trigger whenever `v_total` is nonzero; that looks like a logic bug. `program_grph_pixel_format` only marks `ABGR16161616F` as floating while `ARGB16161616F` falls through without setting `floating`, matching the in-code comment that this is suspicious.
- Study notes: address programming always writes high address registers first, and flip programming uses `GRPH_UPDATE_LOCK` plus `GRPH_SURFACE_UPDATE_H_RETRACE_EN` to choose immediate vs retrace-synced behavior.
