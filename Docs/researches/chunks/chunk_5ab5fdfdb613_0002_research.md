# Chunk Research: chunk_5ab5fdfdb613_0002

Source: `sources/linux/drivers/staging/media/ipu3/ipu3-tables.c`
Line range: 8067-9609

## Scope Notes

This chunk starts inside the `imgu_css_bds_configs[]` initializer and ends at the close of `imgu_css_awb_defaults`. It covers the tail of the BDS downscaler factor table, scaler FIR coefficient tables, the GDC LUT, XNR3 VMEM defaults, and many ISP/default ACC parameter objects consumed by IPU3 CSS parameter setup. It does not include the start of `imgu_css_bds_configs[]`, the top-level include and `X` macro definition except as cross-chunk context, or any later objects after line 9609.

## APIs and Data Objects

- Tail of `const struct imgu_css_bds_config imgu_css_bds_configs[IMGU_BDS_CONFIG_LEN]`: this chunk contains the end of the scale factor 32/(32+86) entry and full entries for factors 87 through 96, then closes the 97-entry BDS table at line 9016.
- `const s32 imgu_css_downscale_4taps[IMGU_SCALER_DOWNSCALE_4TAPS_LEN]`: 128 fixed-point luma scaler FIR coefficients, each expressed as `IMGU_SCALER_FP * <double literal>`.
- `const s32 imgu_css_downscale_2taps[IMGU_SCALER_DOWNSCALE_2TAPS_LEN]`: 64 fixed-point chroma scaler FIR coefficients.
- `const s16 imgu_css_gdc_lut[4][256]`: four 256-entry geometric distortion correction LUT rows loaded into GDC hardware registers.
- `const struct imgu_css_xnr3_vmem_defaults imgu_css_xnr3_vmem_defaults`: 16-entry XNR3 VMEM default arrays `x`, `a`, `b`, and `c`.
- Default UAPI/ABI parameter objects: `imgu_css_bnr_defaults`, `imgu_css_dm_defaults`, `imgu_css_ccm_defaults`, `imgu_css_gamma_lut`, `imgu_css_csc_defaults`, `imgu_css_cds_defaults`, `imgu_css_shd_defaults`, `imgu_css_iefd_defaults`, `imgu_css_yds_defaults`, `imgu_css_chnr_defaults`, `imgu_css_y_ee_nr_defaults`, `imgu_css_tcc_gain_pcwl_lut`, `imgu_css_tcc_r_sqr_lut`, `imgu_css_anr_defaults`, `imgu_css_awb_fr_defaults`, `imgu_css_ae_grid_defaults`, `imgu_css_ae_ccm_defaults`, `imgu_css_af_defaults`, and `imgu_css_awb_defaults`.
- All objects in this chunk have external linkage and are declared in `ipu3-tables.h`, except the enclosing context for the already-open BDS initializer is defined earlier in this same source file.

## Control Flow and Use Sites

There is no executable control flow in this chunk. The behavior is data-driven:

- BDS entries encode horizontal and vertical phase arrays, packed sample patterns, pattern lengths, and `hor_ds_en`/`ver_ds_en` enable flags for heavy downscaling ratios. The visible entries all set both downscale enable flags to `1`.
- The last BDS entry, scale factor 32/(32+96) = 0.25, is the most compact visible entry: one even phase, one odd phase, `ptrn_arr = 0x9`, and `sample_patrn_length = 8`.
- `imgu_css_downscale_4taps` and `imgu_css_downscale_2taps` are consumed by scaler setup code in `ipu3-css-params.c`. The luma path passes the 4-tap table with `IMGU_SCALER_TAPS_Y`; the chroma path passes the 2-tap table with `IMGU_SCALER_TAPS_UV`.
- `imgu_css_gdc_lut` is loaded directly by `ipu3-css.c` during GDC initialization. Each index combines row 0/1 into one 32-bit write and row 2/3 into the next 32-bit write, masking each signed 16-bit entry with `IMGU_GDC_LUT_MASK`.
- Most remaining objects are fallback defaults in `ipu3-css-params.c`: if userspace has not supplied a given parameter block and no old ACC block is available, the driver copies these constants into the CSS/ACC parameter buffer.
- Some defaults are reused for multiple pipeline slots. For example `imgu_css_yds_defaults` feeds `yds_c0`, `yds`, and `yds2`; `imgu_css_chnr_defaults` feeds both `chnr_c0` and `chnr`.
- `imgu_css_tcc_gain_pcwl_lut` and `imgu_css_tcc_r_sqr_lut` are copied into the static part of the TCC configuration together.
- `imgu_css_af_defaults` is not copied as a whole at its visible use site; `filter_config` and `grid_cfg` are copied into `acc->af.config`.

## State and Configuration Semantics

- The chunk is immutable global state: every object is `const`, shared process-wide, and does not maintain runtime state.
- The local `X` values visible in many initializers are macro-expanded don't-care zeros. That macro is defined near the top of the file outside this chunk as `#define X 0`.
- BDS phase records are positional ABI data. They rely on struct layout from `struct imgu_abi_bds_phase_arr`, `struct imgu_abi_bds_ptrn_arr`, and `struct imgu_css_bds_config`.
- The scaler FIR coefficient arrays store compile-time floating-point expressions converted to `s32`. Because `IMGU_SCALER_FP` is `BIT(31)`, the expressions depend on compile-time arithmetic and conversion to signed 32-bit values.
- The GDC table values are within the documented hardware range masked by `IMGU_GDC_LUT_MASK` before register writes. Negative entries are intentionally represented as signed values, then encoded by masking.
- XNR3 defaults contain LUT-like segments for threshold or curve state. `ipu3-css-params.c` indexes them modulo `IMGU_XNR3_VMEM_LUT_LEN` when filling VMEM.
- BNR defaults include white-balance gains, thresholds, optical center, LUT, bad-pixel control, and denoise-detect control. A later setup path overwrites `acc->bnr.column_size` with the current TNR frame width after copying these defaults.
- Color processing defaults include CCM and CSC 3x4 matrices, gamma correction LUT values ending at 8191, and CDS settings with CSC enabled.
- SHD defaults enable shading correction with a 73x55 grid, 2^7 block dimensions, zero starts, gain factor zero, and black-level components at zero.
- IEFd, CHNR, Y EE NR, TCC, and ANR defaults carry many tuned constants for image enhancement/noise reduction. These are ABI/UAPI structures rather than code-level algorithms in this file.
- AWB/AWB_FR/AE/AF defaults configure 16x16 statistics grids. AWB_FR and AF use `x_start = 10` and `y_start = 2 | IPU3_UAPI_GRID_Y_START_EN`, while AWB and AE start at zero.

## Dependencies

- `ipu3-tables.h` provides `IMGU_BDS_CONFIG_LEN`, scaler table lengths, `IMGU_SCALER_FP`, XNR3/GDC lengths, `struct imgu_css_bds_config`, `struct imgu_css_xnr3_vmem_defaults`, and extern declarations for every object in this chunk.
- `ipu3-abi.h` provides ABI-side structs used by BDS and ANR, GDC register constants and mask, scaler constants, and ACC buffer layout types that include the UAPI structs.
- `include/uapi/intel-ipu3.h` provides the UAPI structures and constants used by most default objects, including BNR, DM, CCM, gamma, CSC, CDS, SHD, IEFd, YDS, CHNR, Y EE NR, TCC, ANR transform/stitch, AWB_FR, AE, AF, and AWB.
- `ipu3-css-params.c` is the main consumer for scaler coefficients and default ACC objects. It selects user-provided values, old values, or these defaults according to per-block `use->...` flags.
- `ipu3-css.c` consumes `imgu_css_gdc_lut` for direct hardware initialization at `IMGU_REG_GDC_LUT_BASE`.
- The constants depend on kernel integer typedefs such as `s16`, `s32`, `u8`, and `u16`, plus `BIT()` from `<linux/bitops.h>`.

## Risks and Edge Cases

- The chunk starts in the middle of the scale factor 86 BDS entry. Its `hor_phase_arr` opening and part of the odd phase list are outside this range, so the visible first lines cannot be interpreted as a standalone declaration.
- The BDS table is large, positional, and manually initialized. Adding or deleting an entry must preserve `IMGU_BDS_CONFIG_LEN == 97`, the scale-factor order, and each nested phase/pattern array's implicit dimensions.
- The visible BDS entries for scale factors 87 through 96 mostly duplicate horizontal and vertical phase arrays. If translated or regenerated, asymmetry should be treated as intentional only after checking the complete table generation source or adjacent chunks.
- The 4-tap and 2-tap scaler arrays rely on floating-point constants in kernel C initializers. Porting to an environment that rejects floating point during build, changes constant-folding behavior, or treats `BIT(31)` differently can change or break these tables.
- `IMGU_SCALER_FP` equals bit 31, which does not fit as a positive signed 32-bit value. The table stores products in `s32`, so exact conversion behavior is sensitive and should be preserved as the original kernel code expects.
- `imgu_css_gdc_lut` has four rows of 256 values, but the declaration in this chunk uses literal `[4][256]` rather than header macros. The extern uses `IMGU_GDC_LUT_UNIT` and `IMGU_GDC_LUT_LEN`; those must remain consistent.
- Many initializer fields use positional form rather than named designators. This is fragile against UAPI/ABI struct layout changes, especially for `imgu_css_dm_defaults`, matrix structs, CDS, YDS, and AE CCM.
- `X` is a don't-care zero marker, not a variable. Automated analysis that treats it as unresolved will overstate missing dependencies.
- Several defaults contain enable bits mixed into scalar values, such as AWB RGBS threshold flags and SHD black-level NF shift. These require the associated UAPI bit definitions to interpret correctly.
- Statistics grid defaults must satisfy documented UAPI ranges and hardware cell limits. The visible 16x16 grids and SHD 73x55 grid depend on downstream slicing/operation generation code outside this chunk.
- TCC gain PCWL LUT is a large plateaued symmetric table. The UAPI constant reports 258 entries, and the initializer must match that exact count.
- `imgu_css_anr_defaults` initializes an ABI wrapper structure but only visibly sets `.transform` and `.stitch`; other `imgu_abi_anr_config` members are zero-initialized. That zero state is part of the default contract.

## Unresolved Cross-Chunk References

- The beginning of `imgu_css_bds_configs[]` and the first part of the scale factor 86 initializer are before line 8067.
- The declaration of `X` and the file-level include context are before this chunk.
- Struct layout and field meanings for all UAPI/ABI types are outside this source chunk in `ipu3-tables.h`, `ipu3-abi.h`, and `include/uapi/intel-ipu3.h`.
- The table consumers in `ipu3-css-params.c` and `ipu3-css.c` are outside this chunk. This report infers runtime behavior from those use sites, not from executable code inside `ipu3-tables.c`.
- The source or generator for these numeric tables is not visible here. The chunk gives tuned constants but no derivation for BDS phase values, scaler FIR coefficients, GDC curves, or image-quality defaults.
- Line 9609 closes `imgu_css_awb_defaults`; any following defaults or file trailer are outside this chunk.
