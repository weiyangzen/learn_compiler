# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl.h

Source group: `group-001446-f2faa0a76c90`
Grouped report: `Docs/researches/groups/group-001446-f2faa0a76c90_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl.h`
- Purpose: public header for SPL’s main APIs and black-level constants.
- Important symbols: `BLACK_OFFSET_RGB_Y`, `BLACK_OFFSET_CBCR`, `spl_calculate_scaler_params`, `spl_get_number_of_taps`.
- Dependencies: `dc_spl_types.h`.
- Integration role: narrow front door for the rest of the display code to request full scaler programming or only tap counts.
- Risks: none beyond the fact that the rich behavior is hidden behind a very small API surface.
- Study notes: the header confirms SPL is intended as a reusable calculation library, not just a private helper.
