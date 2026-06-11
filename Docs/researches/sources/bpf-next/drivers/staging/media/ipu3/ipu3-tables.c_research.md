# Research: sources/bpf-next/drivers/staging/media/ipu3/ipu3-tables.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/staging/media/ipu3/ipu3-tables.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/staging/media/ipu3/ipu3-tables.c/chunk-6877b9497b3c-00001-of-00002_research.md` |
| 2 | 262144-316151 | `Docs/researches/chunks/sources/bpf-next/drivers/staging/media/ipu3/ipu3-tables.c/chunk-6877b9497b3c-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6877b9497b3c-00001-of-00002`

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-tables.c`

This chunk is a generated/static lookup-table source for the Intel IPU3 staging media driver. It defines `imgu_css_bds_configs`, a `const struct imgu_css_bds_config` array indexed by `IMGU_BDS_CONFIG_LEN`, containing Bayer down-scaling configuration data for many scale ratios of the form `32 / (32 + n)`.

Important visible symbols and configuration:
- `#include "ipu3-tables.h"` supplies the struct definitions and constants such as `IMGU_BDS_CONFIG_LEN`.
- `#define X 0` defines a “don’t care” value, though it is not used in the visible chunk.
- `imgu_css_bds_configs` is the main exported table in this chunk.
- Each entry contains:
  - `hor_phase_arr` and `ver_phase_arr`, each split into `.even` and `.odd` coefficient rows.
  - `ptrn_arr`, a packed bit-pattern array used with the sampling pattern.
  - `sample_patrn_length`, apparently the bit-length/period of the sample pattern.
  - `hor_ds_en` and `ver_ds_en`, enabling horizontal/vertical down-scaling.
- The first entry is scale factor `1`, with down-scaling disabled and a short pattern. Later entries enable both directions.

Dependencies are minimal at C level: this file depends on `ipu3-tables.h` for ABI/layout correctness. The dense numeric literals are hardware-facing data: coefficient counts, signed ranges, array dimensions, and pattern widths must match the struct layout expected by the IPU3 CSS configuration path.

Integration role: this table is likely consumed by driver code that chooses a BDS configuration for a requested scaling ratio, then programs the IPU3 image processing pipeline. Horizontal and vertical phase arrays are identical in the visible entries, indicating symmetric scaling kernels for both axes.

Risks:
- The file is almost entirely hand-maintained or generated constants; small numeric edits can silently corrupt image scaling.
- Array shape must exactly match `struct imgu_css_bds_config`; compile-time success does not guarantee semantic correctness.
- `sample_patrn_length` and `ptrn_arr` must stay consistent. A mismatch could cause wrong decimation cadence.
- This chunk ends mid-initializer in the scale factor `32 / (32 + 86)` entry, so the complete array and closing syntax are not visible here.

Study notes:
- Treat this as calibration/firmware-style data, not algorithmic code.
- Compare entries by scale factor comments; smaller ratios use longer sampling periods and different coefficient families.
- The transition near scale factor `0.5` changes coefficient style: values become mostly non-negative and look more like interpolation/downsample kernels.
- To understand behavior, read `ipu3-tables.h` next for field sizes, signedness, and any comments tying these constants to hardware register formats.

### Chunk 2: `chunk-6877b9497b3c-00002-of-00002`

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-tables.c`

This chunk is a data-table portion of the Intel IPU3 media driver. It provides static ISP/CSS defaults and lookup tables used to program image-processing blocks rather than executable logic.

Purpose:
- Supplies scaler phase/sample-pattern tables for heavy downscale ratios, visible here from roughly `32 / (32 + 87)` through `32 / (32 + 96)` down to `0.25`.
- Defines fixed-point filter kernels for scaler downsampling:
  - `imgu_css_downscale_4taps`
  - `imgu_css_downscale_2taps`
- Defines default tuning/configuration tables for ISP blocks: GDC, XNR3, BNR, demosaic, CCM, gamma, CSC, CDS, shading, IEFD, YDS, CHNR, Y edge enhancement/noise reduction, TCC, ANR, AWB, AE, and AF.

Important symbols/configuration:
- `imgu_css_downscale_4taps[IMGU_SCALER_DOWNSCALE_4TAPS_LEN]`: symmetric 4-tap filter coefficients scaled by `IMGU_SCALER_FP`; includes negative side lobes.
- `imgu_css_downscale_2taps[IMGU_SCALER_DOWNSCALE_2TAPS_LEN]`: symmetric 2-tap positive filter coefficients.
- `imgu_css_gdc_lut[4][256]`: four 256-entry signed LUTs for geometric distortion correction.
- `imgu_css_xnr3_vmem_defaults`: XNR3 VMEM defaults with `x`, `a`, `b`, `c` arrays.
- `imgu_css_bnr_defaults`: Bayer noise reduction defaults, including white-balance gains, threshold coefficients, LUT, bad-pixel control, and denoise detection control.
- `imgu_css_dm_defaults`, `imgu_css_ccm_defaults`, `imgu_css_csc_defaults`: demosaic, color correction matrix, and color-space conversion defaults.
- `imgu_css_gamma_lut`: monotonic gamma correction LUT ending at `8191`.
- `imgu_css_shd_defaults`: shading grid defaults, notably `73x55`, block sizes `2^7`, and enabled shading.
- `imgu_css_iefd_defaults`: detailed edge/detail enhancement configuration with many nested control units.
- `imgu_css_anr_defaults`: adaptive noise reduction defaults with transform and stitch sections.
- `imgu_css_awb_fr_defaults`, `imgu_css_ae_grid_defaults`, `imgu_css_af_defaults`, `imgu_css_awb_defaults`: 3A grid/config defaults.

Dependencies:
- Uses kernel integer typedefs such as `s16` and `s32`.
- Depends on IPU3 UAPI/ABI structs and constants visible by name only here, including `ipu3_uapi_*`, `imgu_abi_anr_config`, `IMGU_SCALER_FP`, scaler table length macros, `IPU3_UAPI_GRID_Y_START_EN`, `IPU3_UAPI_SHD_BLGR_NF_SHIFT`, and AWB threshold flags.
- Uses `X` placeholders in many initializers; the definition is outside this chunk.

Integration role:
- These constants are likely consumed by IPU3 pipeline setup code to populate firmware/ABI parameter buffers or V4L2 UAPI configuration structs.
- The scaler table entries combine horizontal/vertical phase arrays, packed pattern words, sample pattern length, and downscale-enable flags, allowing lookup-based scaler programming for fixed scale factors.
- Default ISP tables provide baseline behavior when userspace or sensor tuning does not override specific blocks.

Risks:
- The chunk is almost entirely positional struct initialization. ABI or struct layout changes can silently corrupt configuration if fields are reordered or sizes change.
- `X` placeholder values are opaque in this chunk; incorrect macro definition would affect many reserved/unused fields.
- Fixed table lengths must match macros such as `IMGU_SCALER_DOWNSCALE_4TAPS_LEN`; mismatches would be compile-time or runtime-sensitive depending on declarations.
- The scaler phase/sample pattern values are hand/generated constants with little local validation; transcription errors could produce subtle image artifacts.
- Negative coefficients and signed LUT values rely on correct signed types and fixed-point conversion behavior.

Study notes:
- Treat this file as hardware-tuning data, not algorithmic code.
- For ABI work, compare every initializer against the corresponding struct definitions before modifying values.
- The horizontal and vertical scaler phase arrays are identical in the visible entries, but that should be verified per table if editing.
- The default grids for AWB/AE/AF are small `16x16` grids; shading uses a larger `73x55` grid.
- The gamma LUT is monotonic and piecewise-spaced; scaler filter tables are symmetric, which is a useful sanity check when validating edits.
