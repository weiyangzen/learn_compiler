# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dsc/rc_calc_fpu.c

Source group: `group-001411-d8c6990abe42`
Grouped report: `Docs/researches/groups/group-001411-d8c6990abe42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dsc/rc_calc_fpu.c`
- Purpose: computes DSC rate-control parameters in floating-point context, using QP lookup tables plus formula-derived offsets and thresholds.
- Important symbols: `_do_calc_rc_params()` is the exported calculator. `get_qp_set()` selects a QP table row via `table_hash`, `MODE_SELECT`, and `TABLE_CASE`. `get_ofs_set()` generates the 15-entry offset set. Local helpers `median3()` and `dsc_roundf()` support policy formulas.
- Dependencies: includes `rc_calc_fpu.h`, `qp_tables.h`, and `amdgpu_dm/dc_fpu.h`; it explicitly calls `dc_assert_fp_enabled()`. It also expects helpers/macros like `swap`, `min`, `memcpy`, and `dm_error` from the surrounding kernel include environment.
- Integration role: fills `struct rc_params` for DSC encoder setup from colour mode, BPC, DRM bpp, native-422/420 mode flag, slice geometry, and DSC minor version.
- Risks: the API parameter `is_navite_422_or_420` is misspelled and easy to copy into other code. `get_qp_set()` silently returns if no table matches and only logs an error if the computed row index exceeds the table size. The index formula assumes table rows are spaced by 0.5 bpp and that incoming bpp aligns with the first row.
- Study notes: minor-version handling matters. For DSC 1.1-style `CM_444`, the code decrements quantization limits and both QP arrays by one. Native 4:2:2 / 4:2:0 modes also reinterpret bpp by dividing the input target in half before lookup.
