# Chunk Research: chunk_75d976520d22_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_sh_mask.h`
Line range: 4456-4866

## Scope

This chunk is the terminal section of the SMU 7.1.1 register shift/mask header used by the AMD DRM driver. It contains only C preprocessor register-field constants and the closing `#endif` for the `SMU_7_1_1_SH_MASK_H` include guard. There are no functions, types, storage definitions, or inline helpers in this range.

The visible definitions cover the tail of the display power timer fields, VDDGFX idle detection and exit fields, LCAC monitor/control fields, ROM/ROM software-access fields, and current video-engine power-gating status masks.

## APIs and Exports

The exported API surface is a collection of `#define` constants following AMD's generated ASIC-register naming convention:

- `REGISTER__FIELD_MASK`: mask bits for a hardware register field.
- `REGISTER__FIELD__SHIFT`: shift count for the same field.

Visible macro families:

- `PWR_DISP_TIMER_5_CONTROL__*` through `PWR_DISP_TIMER_15_CONTROL__*`: display timer interrupt count, enable, running, mask, status, acknowledge, and interrupt bits. Line 4456 starts inside the `PWR_DISP_TIMER_5_CONTROL` family; its earlier count and enable-mask definitions are outside this chunk.
- `PWR_DISP_TIMER_CONTROL2__DISP_TIMER_PULSE_WIDTH_*`: pulse-width field for display timer control.
- `VDDGFX_IDLE_PARAMETER__*`, `VDDGFX_IDLE_CONTROL__*`, and `VDDGFX_IDLE_EXIT__*`: threshold, unit, enable/detect/state/forced-exit, and BIF exit request bits for VDDGFX idle handling.
- `LCAC_MC0_*` through `LCAC_MC3_*` and `LCAC_CPL_*`: limit/current activity counter or monitor-control fields with enable, threshold, block ID, signal ID, and override select/value registers.
- `ROM_SMC_IND_INDEX__*` and `ROM_SMC_IND_DATA__*`: full-width indirect ROM SMC index/data fields.
- `ROM_CNTL__*`, `ROM_STATUS__*`, `CGTT_ROM_CLK_CTRL0__*`, `ROM_INDEX__*`, `ROM_DATA__*`, and `ROM_START__*`: ROM clocking, chip-select timing, busy status, clock-gating timing/overrides, index/data, and start-address fields.
- `PAGE_MIRROR_CNTL__*`: page mirror base address, invalidate, enable, and usage fields.
- `ROM_SW_CNTL__*`, `ROM_SW_STATUS__*`, `ROM_SW_COMMAND__*`, and `ROM_SW_DATA_1__*` through `ROM_SW_DATA_64__*`: software ROM command size/data-size/return-data control, completion status, command instruction/address split, and 64 full-width data registers.
- `CURRENT_PG_STATUS__VCE_PG_STATUS_MASK` and `CURRENT_PG_STATUS__UVD_PG_STATUS_MASK`: video codec engine power-gating status bits.

Consumers pair these masks with register address macros from companion `_d.h` files, such as `smu_7_1_1_d.h` definitions for `ixPWR_DISP_TIMER_*`, `ixVDDGFX_IDLE_CONTROL`, `ixLCAC_MC0_CNTL`, `ixROM_SW_COMMAND`, and `ixCURRENT_PG_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. Its compile-time structure is:

1. Continue the repeated `PWR_DISP_TIMER_N_CONTROL` field schema for timers 5-15.
2. Define shared timer pulse-width and VDDGFX idle/exit fields.
3. Define repeated LCAC monitor-control and override fields for MC0-MC3 plus CPL.
4. Define ROM indirect, ROM controller, page mirror, clock-gating, index/data/start, software command/control/status, and software data-buffer fields.
5. Define current VCE/UVD power-gating status masks.
6. Close the header guard with `#endif`.

Runtime behavior is entirely determined by code that includes this header and uses the constants in MMIO/SMC register read-modify-write paths.

## State and Data Model

The chunk models hardware register state as fixed 32-bit bitfields:

- Display timer controls reserve bits 0-24 for `DISP_TIMER_INT_COUNT`, bit 25 for enable, bit 26 for running, bit 27 for interrupt mask, bit 28 for status, bit 29 for status acknowledge, and bit 30 for interrupt state. This pattern repeats for timers 6-15 and is partially visible for timer 5.
- `PWR_DISP_TIMER_CONTROL2` exposes a 10-bit pulse-width field.
- VDDGFX idle state uses a 16-bit threshold plus 4-bit threshold unit, with individual control bits for enable, detect, forced exit, and SMC idle state.
- LCAC control registers use bit 0 as enable, bits 1-16 as threshold, bits 17-21 as block ID, and bits 22-29 as signal ID. Override select/value registers are full-width.
- ROM control state includes SCK overwrite, clock gating, chip-select setup/hold timing, and prescale fields for reference and crystal clocks.
- ROM software command state splits an 8-bit instruction from a 24-bit address, and each `ROM_SW_DATA_N` register exposes a full 32-bit data field.
- Current power-gating status exposes VCE on bit 1 and UVD on bit 2.

The header does not enforce value ranges. Callers must apply the correct shifts and masks or use local helper macros where available.

## Dependencies and Integration Points

This chunk depends on the earlier part of the same header for the include guard opening, file provenance, and preceding SMU 7.1.1 register-field definitions. It depends on companion offset/address headers, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_d.h`, for the actual `ix*` register addresses.

Observed integration points in the AMD DRM tree include:

- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_hwmgr.c` writes LCAC MC/CPL control registers through `cgs_write_ind_register()` and `ixLCAC_*` addresses; the constants in this chunk document the bit layout behind those literal control values.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/uvd_v6_0.c` and `uvd_v5_0.c` read `ixCURRENT_PG_STATUS` or APU-specific variants and test `CURRENT_PG_STATUS__UVD_PG_STATUS_MASK` before clock-gating inspection.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/vce_v3_0.c` reads current power-gating state and tests `CURRENT_PG_STATUS__VCE_PG_STATUS_MASK` before VCE clock-gating inspection.
- ROM and display-timer fields are hardware ABI metadata for any SMU/ROM access paths that include this generated header together with the matching register-address header.

## Risks and Invariants

- Generated register constants are hardware ABI. Any incorrect mask or shift can silently program the wrong SMU register bits and cause power, display, ROM, or video-engine failures.
- Line 4456 begins in the middle of the `PWR_DISP_TIMER_5_CONTROL` family, so chunk-local review alone cannot validate the full timer-5 schema.
- Repeated timer and ROM data-register definitions are easy to corrupt with manual edits. Timer 5-15 fields and `ROM_SW_DATA_1` through `ROM_SW_DATA_64` should remain mechanically consistent unless hardware documentation says otherwise.
- Several full-width masks use `0xffffffff` without a `U` or `UL` suffix. In C expressions this can interact with signed integer promotion depending on the consumer expression, although these generated AMD headers commonly rely on this style.
- Multi-bit fields such as thresholds, block IDs, signal IDs, ROM timings, prescales, page mirror usage, command/data sizes, and ROM command addresses require callers to validate input width before shifting.
- Power-gating status masks are directly used as control-flow guards in video code; a mismatch between bit definitions and hardware generation can lead drivers to touch UVD/VCE registers while the block is power-gated.
- This chunk closes the include guard. Merged reports or generated replacements must preserve the terminal `#endif` placement.

## Unresolved Cross-Chunk References

- The earlier `PWR_DISP_TIMER_5_CONTROL__DISP_TIMER_INT_COUNT_*` and `DISP_TIMER_INT_ENABLE_MASK` definitions are outside this chunk.
- Timer families 0-4 and the opening of the display timer section are outside this chunk, so complete timer symmetry must be checked in earlier chunks.
- The include guard opening, license/provenance comment, and earlier register families are outside this chunk.
- Register address definitions for the visible field macros are not in this file; they must be resolved through companion SMU 7.1.1 `_d.h` headers and any selected ASIC include path.
- The actual ROM command protocol, allowed instruction values, data count semantics, and page mirror usage meanings are not described here.
- APU-specific `ixCURRENT_PG_STATUS_APU` usage appears in consumers, but the matching address macro is not visible in this chunk for SMU 7.1.1.
