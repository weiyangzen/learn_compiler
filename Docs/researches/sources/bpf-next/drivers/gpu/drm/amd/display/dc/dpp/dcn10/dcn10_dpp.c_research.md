# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn10/dcn10_dpp.c

Source group: `group-001417-82563c466081`
Grouped report: `Docs/researches/groups/group-001417-82563c466081_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn10/dcn10_dpp.c`
- Purpose: DCN1.0 DPP implementation for scaler, color pipeline, cursor control, and basic DPP lifecycle/state handling.
- Important symbols: `dpp_read_state`, `dpp1_get_optimal_number_of_taps`, `dpp_reset`, `dpp1_cnv_setup`, cursor setters, `dpp1_dppclk_control`, and constructor `dpp1_construct`; the `dcn10_dpp_funcs` table is the integration anchor.
- Dependencies: register access helpers/macros, `dcn10_dpp` register layouts, DC fixed-point/scaler types, color-space and pixel-format enums, and lower-level CM/DSCL helper functions.
- Integration role: hardware-specific backend behind the generic `struct dpp` interface; wrapper code elsewhere calls through `dpp_funcs`.
- Risks: many format encodings and register values are magic-number based; scaler tap selection mutates ratios when exactly `4.0`, and some YUV formats forcibly disable cursor paths.
- Study notes: read this file as “policy plus register orchestration” rather than raw math; most complex operations are delegated to sibling DSCL/CM helpers via the function table.
