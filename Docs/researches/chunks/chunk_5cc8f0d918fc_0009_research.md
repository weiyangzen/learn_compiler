# Chunk Research: chunk_5cc8f0d918fc_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 20180-22688

## Scope

This chunk is a middle slice of the generated DCN 3.2.0 ASIC register shift/mask header. It contains preprocessor constants only: `#define` macros for register bitfield `__SHIFT` values and `_MASK` values. There are no functions, structs, enums, includes, executable statements, or local mutable objects in this range.

The chunk starts inside `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_2_3`, at the final mask for region 3 segment count, then continues through the rest of the MPCC MCM2 1D LUT RAMA/RAMB tail. It then covers a complete `dcn_dc_mpc_mpcc_mcm3_dispdec` address block, a complete `dcn_dc_mpc_mpc_ocsc_dispdec` address block, complete ABM0 and ABM1 OPP ABM blocks, and the start of the ABM2 OPP ABM block. It ends inside `ABM2_DC_ABM1_HG_MISC_CTRL`, after shift definitions and before the corresponding masks.

Visible address-block transitions are:

- Continuation of MPCC MCM2 1D LUT RAMA/RAMB fields and `MPCC_MCM2_MPCC_MCM_MEM_PWR_CTRL`.
- `dcn_dc_mpc_mpcc_mcm3_dispdec`: `MPCC_MCM3_*` shaper, 3D LUT, 1D LUT, RAMA/RAMB region, and memory-power fields.
- `dcn_dc_mpc_mpc_ocsc_dispdec`: `MPC_OUT*` mux, denorm, output CSC format/mode/matrix fields for four outputs.
- `dcn_dc_opp_abm0_dispdec`: complete `ABM0_*` backlight/PWM, ambient backlight modulation, ACE, luma statistics, histogram, and lock fields.
- `dcn_dc_opp_abm1_dispdec`: complete `ABM1_*` version of the same ABM register layout.
- `dcn_dc_opp_abm2_dispdec`: partial `ABM2_*` block through `ABM2_DC_ABM1_HG_MISC_CTRL` shift definitions.

## APIs And Data Defined

- The public API surface in this line range is 2,094 generated macros: 1,052 `__SHIFT` constants and 1,042 `_MASK` constants.
- Macros follow the generated naming convention `<REGISTER>__<FIELD>__SHIFT` for bit positions and `<REGISTER>__<FIELD>_MASK` for field masks.
- All values are compile-time hexadecimal constants, mostly 32-bit masks with `L` suffixes.
- Common repeated field layouts include low/high 16-bit pairs with masks `0x0000FFFFL` and `0xFFFF0000L`, LUT region pairs with offsets and segment counts at shifts `0x0`, `0xc`, `0x10`, and `0x1c`, and lock/update/status bits in the high nibble of a 32-bit register.

Major register families in this chunk:

- `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_*`: continuation of the MCM2 1D LUT RAMA region-pair table. The first visible line belongs to region pair `2_3`; region pairs `4_5` through `32_33` are complete in this chunk.
- `MPCC_MCM2_MPCC_MCM_1DLUT_RAMB_*`: full visible MCM2 1D LUT RAMB start controls, per-channel start slope/base fields, end controls, per-channel offsets, and region pairs `0_1` through `32_33`.
- `MPCC_MCM2_MPCC_MCM_MEM_PWR_CTRL`: memory-power force, disable, low-power mode, and state fields for MCM2 shaper, 3D LUT, and 1D LUT memories.
- `MPCC_MCM3_MPCC_MCM_SHAPER_*`: MCM3 shaper mode/current state, offsets, scales, LUT index/data/write-enable fields, RAMA/RAMB start/end controls, and RAMA/RAMB region-pair tables.
- `MPCC_MCM3_MPCC_MCM_3DLUT_*`: MCM3 3D LUT mode/size/current mode, index, 16-bit packed data, 30-bit data path, read/write control, output normalization factor, and per-channel output offset/scale.
- `MPCC_MCM3_MPCC_MCM_1DLUT_*`: MCM3 1D LUT mode/select/current state, LUT index/data/control, RAMA/RAMB start/slope/base/end/offset fields, and complete RAMA/RAMB region-pair tables.
- `MPCC_MCM3_MPCC_MCM_MEM_PWR_CTRL`: same memory-power field layout as MCM2, but for MPCC MCM instance 3.
- `MPC_OUT0_*` through `MPC_OUT3_*`: per-output mux selection, rate/flow-control status and controls, denorm clamp controls, denorm clamp values, CSC mode/current mode, and two-bank output CSC coefficient registers.
- `MPC_OUT_CSC_COEF_FORMAT`: coefficient-format selectors for OCSC0 through OCSC3.
- `ABM0_*`, `ABM1_*`, and partial `ABM2_*`: PWM levels, ABM enable/control, sample-rate controls, group locks, ABM processing control, IPCSC coefficient selection, ACE slope/offset/threshold controls, HGLS read progress, histogram/luma statistic controls and results, and master lock fields.

## Control Flow

There is no direct runtime control flow in this chunk. It is declarative register metadata consumed by AMD display driver code that performs MMIO register packing, updates, and reads.

The typical consuming flow is:

1. A DCN 3.2 source file includes this header together with the matching offset header.
2. Register lists or register-helper macros refer to these symbolic field names directly or through token pasting.
3. Helper macros combine a field value with the generated `__SHIFT` and `_MASK` pair to pack, update, clear, or extract one bitfield in a 32-bit register.
4. The resulting MMIO operation programs MPC MPCC color-management LUTs, MPC output mux/CSC/denorm state, or OPP ABM/PWM/histogram hardware state.

Because this chunk only supplies bit layout data, it can affect runtime behavior without containing branches itself. An incorrect constant can make a consuming path write adjacent bits, read stale status, select the wrong LUT bank, or target the wrong output/ABM instance while still compiling cleanly.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these macros to mutate or inspect DCN 3.2.0 display hardware state.
- MPCC MCM state controlled by visible fields includes shaper configuration, shaper LUT access, 3D LUT mode/data/read-write behavior, 1D LUT mode/data/control, per-channel RAM A/B piecewise-linear start/end/slope/base/offset values, region segmentation tables, and memory-power controls.
- MPC output state controlled by visible fields includes output mux selection, rate-control overflow/error acknowledgement, flow-control counts, denorm min/max clamps, denorm mode, OCSC coefficient format, OCSC mode/current state, and two banks of CSC matrix coefficients for outputs 0 through 3.
- ABM state controlled by visible fields includes ambient/user/target/current/final/minimum PWM levels, ABM enable and auto-update controls, PWM update sample rates, register lock/update-pending behavior, ABM enable/bypass, IPCSC coefficient selection, ACE slope/offset/threshold tables, missed-frame status and clears, HGLS read-progress/missed-frame status, histogram mode/bin configuration, luma statistics, histogram bin shift controls, histogram result registers, and master locks.
- Many fields represent synchronized or double-buffered hardware state. Examples include `*_REG_LOCK`, `*_UPDATE_PENDING`, `*_UPDATE_AT_FRAME_START`, `*_FRAME_START_DISP_SEL`, `*_READBACK_DB_REG_VALUE_EN`, and `*_IGNORE_MASTER_LOCK_EN`.
- Several fields are status or clear/acknowledge bits, such as MPC output rate-control overflow/error acknowledge, ACE missed-frame status/clear, and HGLS missed-frame status/clear.

## Dependencies

- This header is protected by the file-level `_dcn_3_2_0_SH_MASK_HEADER` include guard opened before this chunk and closed after later chunks.
- The companion offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`, supplies register addresses and base indices. This chunk supplies only field shifts and masks.
- In-tree include sites found for the DCN 3.2.0 offset and shift/mask pair include:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`
- Field macros are normally consumed by AMD display register-helper patterns such as `REG_FIELD`, `REG_UPDATE`, `REG_SET`, `REG_GET`, generated register lists, and DCN resource/DMUB/IRQ/GPIO setup code.
- Hardware semantics depend on the DCN 3.2.0 ASIC register database that generated this header. The generator and source database are not visible in this chunk.

## Risks And Invariants

- Generated-map fidelity is the main invariant. Manual edits to a shift or mask can silently corrupt MMIO field packing.
- Shift/mask pairs must remain consistent: each mask must cover the bit range implied by its shift and field width. This chunk has many repeated region tables where a single wrong constant would be hard to spot manually.
- Macro names are part of the API. Token-pasting consumers depend on exact spellings, including instance suffixes such as `MPCC_MCM2`, `MPCC_MCM3`, `MPC_OUT0` through `MPC_OUT3`, and `ABM0` through `ABM2`.
- The line range crosses hardware instances. Confusing MCM2 and MCM3, output 0-3, or ABM0-2 can compile while programming the wrong pipe or output path.
- LUT region fields are densely packed. Region pairs use low bits for the even region and high bits for the odd region; an offset/segment-count mix-up can corrupt piecewise LUT programming.
- Memory-power control fields are stateful and adjacent. Wrong packing can force, disable, or misreport shaper/3D LUT/1D LUT memory power state.
- Double-buffered and frame-synchronized ABM fields rely on lock/update-pending semantics. Misusing lock, update-at-frame-start, readback, or ignore-master-lock fields can cause missed updates or reads from the wrong buffer.
- Status and clear bits appear next to ordinary configuration fields. Incorrect masks can clear missed-frame/error indicators or acknowledge MPC rate-control errors unintentionally.
- This chunk starts and ends inside register definitions, so local completeness checks must account for definitions that begin before line 20180 and continue after line 22688.

## Unresolved Cross-Chunk References

- Lines before 20180 contain the include guard, earlier DCN 3.2.0 register field families, the beginning of the MPCC MCM2 block, and most of `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_2_3`. This chunk begins with only the final visible mask for that region-pair register.
- Lines after 22688 contain the `_MASK` definitions for `ABM2_DC_ABM1_HG_MISC_CTRL`, the rest of the ABM2 block, later ABM/PHY/register field families, and the final `#endif`.
- Absolute MMIO addresses cannot be derived from this chunk alone because register offsets and base indices live in the companion offset header.
- The C call sites that choose values for these fields are outside this chunk. Control-flow intent here is inferred from generated register and field names plus address-block comments, not from executable code in this slice.
- The authoritative register-generation source is not present, so this report cannot validate whether repeated masks, reserved gaps, and field widths are hardware-intentional beyond local consistency.
