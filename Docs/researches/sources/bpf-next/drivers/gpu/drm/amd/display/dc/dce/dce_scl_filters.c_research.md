# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_scl_filters.c

Source group: `group-001391-3c7e0459a6bb`
Grouped report: `Docs/researches/groups/group-001391-3c7e0459a6bb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_scl_filters.c`
- Purpose: compiled-in scaler filter coefficient tables plus small selectors that choose a table based on scaling ratio and tap count.
- Important symbols: many `filter_*tap_*p_*` constant arrays, and selector helpers `get_filter_2tap_16p`, `get_filter_3tap_16p`, `get_filter_4tap_64p`, etc.
- Dependencies/integration: depends on `transform.h` and fixed-point helpers/macros like `dc_fixpt_one` and `dc_fixpt_from_fraction`; likely consumed by scaler programming code elsewhere.
- Visible behavior: selection thresholds are coarse ratio buckets: `<1.0`, `<4/3`, `<5/3`, else final table. Only 2-tap tables are ratio-independent.
- Risks: no bounds/metadata are carried with the returned pointer, so callers must know exact table layout by convention. This file is data-heavy and correctness-sensitive; accidental reordering or size mismatch would not be caught here.
- Study notes: all tables are static `uint16_t` coefficient dumps with comments documenting taps/phases/ratio/sharpness/quantization, so this is a good reference for scaler kernel families rather than control flow.
