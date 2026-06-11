# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn401/dcn401_hubbub.c

Source group: `group-001423-680a923c5e7c`
Grouped report: `Docs/researches/groups/group-001423-680a923c5e7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn401/dcn401_hubbub.c`
- Purpose: DCN4.01 HUBBUB implementation. This is a larger architectural shift: watermarks use a `dcn4x` layout, only A/B sets are programmed for many paths, DCC logic moves to Addr3/swizzle-aware plane0/plane1 handling, and DET/COMPBUF programming becomes segment-based.
- Important symbols/configuration: `dcn401_init_crb()` reads current DET/COMPBUF segments and only reserves 64B compbuf space; `hubbub401_program_*_watermarks()` program urgency/stutter/pstate/usr with raw values rather than ns-to-refclk conversion; `hubbub401_get_dcc_compression_cap()` supports dual-plane formats and per-plane DCC controls using `hubbub401_det_request_size()`; `dcn401_program_det_segments()`, `dcn401_program_compbuf_segments()`, `dcn401_wait_for_det_update()` operate directly in segments; `dcn401_program_arbiter()` updates timeout and `DCHUBBUB_HW_DEBUG` bit 5 according to DML2 arbiter input.
- Dependencies: still reuses generic helpers for VM init, read-state, self-refresh, request limit, and usr-force; introduces dependency on `struct dml2_display_arb_regs` and new function pointers like `dcc_support_swizzle_addr3`.
- Integration role: this file is the visible migration point from older DCN3.x abstractions to DCN4.x-specific watermark/DCC models and DML2 arbiter programming.
- Risks/study notes: DCC capability code is complex and strongly data-dependent; it clamps effective plane dimensions and adjusts dual-plane swath math for P010 packing. Watermark init/readback only handle A/B sets, reflecting a narrower DCN4.01 bank model than DCN3.x/DCN4.2.
