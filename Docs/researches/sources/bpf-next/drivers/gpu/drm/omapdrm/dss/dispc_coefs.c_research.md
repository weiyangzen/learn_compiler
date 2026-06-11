# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/dispc_coefs.c

Source group: `group-001755-f762838ef100`
Grouped report: `Docs/researches/groups/group-001755-f762838ef100_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/dispc_coefs.c`
- Purpose: static scaler FIR coefficient tables and lookup routine for DISPC horizontal/vertical resampling.
- Important symbols/configuration:
  - Families `coef3_M*` and `coef5_M*` provide 3-tap and 5-tap coefficient sets, each with 8 phases of `struct dispc_coef`.
  - `dispc_ovl_get_scale_coef(int inc, int five_taps)` maps increment ratio buckets (`inc / 128`) to an appropriate coefficient family.
- Dependencies:
  - Uses `struct dispc_coef` from `dispc.h`.
  - Consumed by `dispc_ovl_set_scale_coef()` in `dispc.c` when programming FIR coefficient registers.
- Integration role:
  - Supplies the static numeric tuning behind DISPC scaling quality; this is the source of the actual resampling kernel programmed into hardware.
  - Special cases for aggressive upscaling choose non-M8 tables to reduce blockiness/outlines.
- Risks:
  - Returning `NULL` for an unsupported increment causes `dispc.c` to log an error and skip coefficient programming; callers depend on the ratio mapping staying aligned with scaler capability logic.
  - The tables are magic-number heavy and hardware-tuned; accidental edits would degrade image quality or scaling correctness without obvious compile-time signals.
- Study notes:
  - Treat this as data plus one selector function, not general image-processing code.
  - The meaningful logic is the bucket table in `dispc_ovl_get_scale_coef()`; the coefficient arrays are opaque calibration constants.
