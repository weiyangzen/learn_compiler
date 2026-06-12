# Chunk Research: chunk_e196d37b88d2_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 39500-42034

## Scope

This chunk is a generated AMD DCN 3.0.1 register shift/mask header slice. It exports C preprocessor constants only; there are no functions, structs, enums, branches, loops, or direct MMIO operations in this range.

The API surface is the usual AMD display register-field contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the field low bit.
- `<REGISTER>__<FIELD>_MASK` gives the field mask, usually a 32-bit hex literal with an `L` suffix.
- Consuming code combines these constants with matching register address macros and AMD DC register helpers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, `SF`, `SR`, and instance-array register tables.

## Exported API Surface

The chunk covers these macro families:

- Tail of DWB gamut remap RAM A and DWB gamut remap RAM B coefficient fields, including packed 16-bit color matrix coefficients `C11` through `C34`.
- DWB output gamma (`DWB_OGAM_*`) control, LUT index/data/control, RAM A/RAM B PWL setup, offsets, and region tables.
- DCHVM control/status/debug registers under `dce_dc_dchvm_hvm_dispdec`.
- MPCC0 through MPCC3 compositor controls, source selects, gains, background color, memory power, and status fields.
- MPCC OGAM0, OGAM1, and OGAM2 complete output-gamma and gamut-remap blocks.
- Start of MPCC OGAM3, through the first fields of `MPCC_OGAM3_MPCC_OGAM_RAMA_START_CNTL_R`.

## Register Blocks And State

### DWB Gamut And OGAM

Lines 39500-40004 continue the Display Writeback color-management block. The visible gamut-remap coefficients are packed as two 16-bit fields per register: low half at shift `0x0` with mask `0x0000FFFFL`, high half at shift `0x10` with mask `0xFFFF0000L`. The chunk starts at the masks for `DWB_GAMUT_REMAPA_C31_C32`, so its shifts are in the previous chunk.

`DWB_OGAM_CONTROL` models output gamma mode, selected RAM, PWL disable, and current-mode/current-select readback. `DWB_OGAM_LUT_INDEX`, `DWB_OGAM_LUT_DATA`, and `DWB_OGAM_LUT_CONTROL` expose indexed LUT programming state, including write color mask, read color selection, read debug, host RAM selection, and config mode.

The DWB OGAM RAM A/RAM B blocks expose identical PWL metadata:

- Per-channel start values and start segment fields for B/G/R.
- Per-channel start base and start slope fields.
- Per-channel end base, end, and end slope fields.
- Per-channel offsets.
- Region descriptors `REGION_0_1` through `REGION_32_33`, each packing two region LUT offsets and two segment counts.

In consuming code, these fields feed DWB color management paths such as `sources/linux/drivers/gpu/drm/amd/display/dc/dwb/dcn30/dcn30_dwb_cm.c`, where DWB OGAM RAM A/B register sets are selected and programmed through `REG(...)`, `REG_SET`, and `REG_UPDATE`.

### DCHVM

Lines 40005-40054 define the `dce_dc_dchvm_hvm_dispdec` block. It provides small control/status/debug fields for display HVM:

- `DCHVM_CTRL0` and `DCHVM_CTRL1` for enable and control bits.
- `DCHVM_CLK_CTRL` for clock gating/force/status fields.
- `DCHVM_MEM_CTRL` for memory light-sleep/power force and state fields.
- `DCHVM_RIOMMU_CTRL0` and `DCHVM_RIOMMU_STAT0` for RIOMMU control and busy/state observation.
- Debug index/data fields in `DCHVM_DEBUG_CTRL0`, `DCHVM_TEST_DEBUG_INDEX`, and `DCHVM_TEST_DEBUG_DATA`.

### MPCC0-MPCC3

Lines 40055-40386 define four repeated MPCC compositor instances under address blocks `dce_dc_mpc_mpcc0_dispdec` through `dce_dc_mpc_mpcc3_dispdec`.

Each MPCC instance exports fields for:

- Top and bottom source selection via `MPCC*_MPCC_TOP_SEL` and `MPCC*_MPCC_BOT_SEL`.
- Output pipe binding via `MPCC*_MPCC_OPP_ID`.
- Alpha, pre-multiply, overlap-only, mode, bias, and secondary ARGB alpha controls via `MPCC*_MPCC_CONTROL`.
- stereo/sideband mode control through `MPCC*_MPCC_SM_CONTROL`.
- update-lock selection through `MPCC*_MPCC_UPDATE_LOCK_SEL`.
- top and bottom blend gains through `MPCC*_MPCC_TOP_GAIN`, `BOT_GAIN_INSIDE`, and `BOT_GAIN_OUTSIDE`.
- background color channels through `MPCC*_MPCC_BG_R_CR`, `BG_G_Y`, and `BG_B_CB`.
- memory power fields through `MPCC*_MPCC_MEM_PWR_CTRL`.
- busy, idle, and mux status through `MPCC*_MPCC_STATUS`.

The four instances use the same bit layouts. The instance number is encoded in the register prefix, while consumers generally map these into MPCC arrays or per-instance register structures.

### MPCC OGAM0-OGAM2

Lines 40387-41993 define complete output-gamma and gamut-remap blocks for MPCC OGAM instances 0, 1, and 2. These are structurally repeated `dce_dc_mpc_mpcc_ogam*_dispdec` blocks.

For each instance, the OGAM portion includes:

- `MPCC_OGAM*_MPCC_OGAM_CONTROL` mode/select/PWL-disable fields plus current mode/select readback.
- Indexed LUT programming through `MPCC_OGAM*_MPCC_OGAM_LUT_INDEX`, `LUT_DATA`, and `LUT_CONTROL`.
- RAM A and RAM B PWL metadata: start controls, start slope/base, end controls, offsets, and `REGION_0_1` through `REGION_32_33`.

For each instance, the gamut-remap portion includes:

- `MPCC_OGAM*_MPCC_GAMUT_REMAP_COEF_FORMAT`.
- `MPCC_OGAM*_MPCC_GAMUT_REMAP_MODE` and current-mode readback.
- A and B coefficient banks, each exposing the same 3x4 matrix coefficient pairs: `C11_C12`, `C13_C14`, `C21_C22`, `C23_C24`, `C31_C32`, and `C33_C34`.

The MPCC gamut remap fields are used by MPC color-management code such as `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.c` and related headers, where mode selection chooses bypass, bank A, or bank B and the packed coefficient registers are programmed as a matrix.

### MPCC OGAM3 Beginning

Lines 41994-42034 start `dce_dc_mpc_mpcc_ogam3_dispdec`. The visible portion includes:

- `MPCC_OGAM3_MPCC_OGAM_CONTROL`.
- `MPCC_OGAM3_MPCC_OGAM_LUT_INDEX`.
- `MPCC_OGAM3_MPCC_OGAM_LUT_DATA`.
- `MPCC_OGAM3_MPCC_OGAM_LUT_CONTROL`.
- `MPCC_OGAM3_MPCC_OGAM_RAMA_START_CNTL_B`.
- `MPCC_OGAM3_MPCC_OGAM_RAMA_START_CNTL_G`.
- The start of `MPCC_OGAM3_MPCC_OGAM_RAMA_START_CNTL_R`, ending after the `EXP_REGION_START_R_MASK` line.

The `MPCC_OGAM3_MPCC_OGAM_RAMA_START_CNTL_R` register is incomplete in this chunk; its segment mask continues in the next chunk.

## Control Flow

There is no runtime control flow in this chunk. Ordering is still meaningful because the generated file is laid out in hardware register order:

1. Complete or partial register groups are introduced by `//<REGISTER>` comments.
2. Address-block comments identify hardware blocks and instances.
3. Each register usually lists all shift macros first, followed by all mask macros.
4. Repeated hardware instances reuse the same bit layout with instance-specific prefixes.

Runtime behavior lives in the AMD display driver code that includes this header and applies the masks/shifts to memory-mapped registers.

## Dependencies

This chunk depends on the broader generated ASIC register ecosystem:

- Matching register address and base-index definitions outside this `_sh_mask.h` file, typically in the paired DCN 3.0.1 offset header.
- AMD DC register helper macros and register table initializers that expect these generated names to match exactly.
- DWB code under `display/dc/dwb/dcn30`, especially DWB gamut/OGAM programming paths.
- MPC/MPCC code under `display/dc/mpc/dcn30` and later resource headers that map MPCC and MPCC OGAM instance registers into arrays or structures.
- Hardware specifications or generator metadata for DCN 3.0.1, which are the source of truth for bit positions and masks.

## Risks And Maintenance Notes

- Generated-file risk: hand-editing a shift or mask can silently corrupt display hardware programming. Fixes should come from the register generator or authoritative hardware tables.
- Boundary risk: this chunk starts mid-register at `DWB_GAMUT_REMAPA_C31_C32` and ends mid-register at `MPCC_OGAM3_MPCC_OGAM_RAMA_START_CNTL_R`.
- Repetition risk: DWB OGAM RAM A/B and MPCC OGAM0/1/2/3 blocks are highly repetitive. A one-instance mismatch may be hard to spot by visual review.
- Packed-field risk: many matrix coefficients and region descriptors share one 32-bit register. Consumers must apply the correct mask/shift pair for the intended coefficient or region half.
- Status/control risk: fields named `*_CURRENT`, `*_PENDING`, `*_BUSY`, `*_IDLE`, and memory power state fields are readback/status surfaces. Treating them as ordinary writable fields in consuming code would be a behavioral bug, but access permissions are not visible in this header.
- Signedness risk: masks such as `0xFFFF0000L`, `0x70000000L`, and high-bit status masks rely on the kernel's existing unsigned register-helper behavior.
- ABI naming risk: generated macro names are consumed mechanically by table-building macros. Apparent misspellings in field names should not be locally corrected unless all generated headers and consumers are regenerated consistently.

## Unresolved Cross-Chunk References

- The shifts for `DWB_GAMUT_REMAPA_C31_C32` are before line 39500; only its two masks are visible here.
- Earlier DWB gamut remap control, coefficient format, mode, and bank A coefficient registers are outside this chunk.
- The complete file header, include guard, and earlier DCN 3.0.1 register blocks are outside this slice.
- The paired offset header, reset values, access permissions, and semantic enumerations are not present in this `_sh_mask.h` range.
- `MPCC_OGAM3_MPCC_OGAM_RAMA_START_CNTL_R` continues after line 42034, beginning with the missing segment mask and then the rest of the MPCC OGAM3 RAM A/RAM B and gamut-remap blocks.
- Runtime call paths are only inferred from matching symbols in DWB/MPC code; this chunk itself does not show which fields are exercised for a given ASIC, display topology, or color-management feature.
