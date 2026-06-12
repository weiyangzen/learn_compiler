# Chunk Research: chunk_823001fd0893_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 24990-27516

## Scope

This chunk is a middle slice of the generated DCN 3.1.2 shift/mask register-field header. It contains preprocessor constants only: `__SHIFT` values and `_MASK` values for fields in display color-processing and adaptive-backlight hardware blocks. There are no functions, structs, enums, statements, or include-guard boundaries in this range.

The slice starts inside the `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_18_19` field group, covers the rest of the visible MPCC OGAM3 RAMA/RAMB region definitions, MPCC OGAM3 gamut-remap fields, MPC output mux/denorm/output CSC fields, MPC RMU global plus RMU0/RMU1 shaper and 3D LUT fields, and ABM0 through the first part of ABM2 fields. It ends after the five `__SHIFT` definitions for `ABM2_DC_ABM1_LS_SAMPLE_RATE`; that register's corresponding `_MASK` definitions continue after this chunk.

## APIs And Data Defined

- The public API surface is a set of C preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This line range has 2,107 `#define` lines: 1,055 shift constants and 1,052 mask constants. The count is intentionally unbalanced because the requested range starts and ends in the middle of register groups.
- MPCC OGAM3 fields define per-channel output gamma piecewise-linear table controls. Visible fields include RAMA regions 18-33, full RAMB start/end/offset/regions 0-33, and gamut-remap coefficient fields.
- MPC output fields cover `MPC_OUT0` through `MPC_OUT3`: output mux selection/status, rate/flow-control fields, denormalization mode and clamp limits, shared output CSC coefficient format, per-output CSC mode, and A/B matrix coefficients.
- MPC RMU fields cover global RMU control and memory power state, plus RMU0 and RMU1 shaper LUT programming, shaper RAMA/RAMB region layouts, 3D LUT mode/index/data/read-write control, output normalization factor, and RGB output offsets.
- ABM fields cover three adaptive backlight instances in this chunk: complete ABM0 and ABM1 field sets, and ABM2 from PWM level/control through the start of `DC_ABM1_LS_SAMPLE_RATE`.
- Common bit layouts repeat across instances. Examples include LUT region pairs with low-region fields at shifts `0x0` and `0xc`, high-region fields at `0x10` and `0x1c`, coefficient pairs split at `0x0` and `0x10`, lock bits at `0x1f`, and pending/readback/update controls in high bits.

## Control Flow

There is no runtime control flow in this chunk. The data influences control flow indirectly through token-pasting register tables and field update helpers:

1. DCN31 resource code includes `dcn_3_1_2_offset.h` and this matching `dcn_3_1_2_sh_mask.h`.
2. Register-list macros bind offsets from the offset header, while mask/shift-list macros paste register and field names from this header into shift/mask structs.
3. Runtime code calls register helpers such as `REG_SET`, `REG_UPDATE`, indexed LUT programming, and MMIO readback helpers using those prebuilt offsets, shifts, and masks.
4. The helper layer shifts field values into position and masks off affected bits before MMIO writes, or masks and shifts read values after MMIO reads.

For MPC, the visible fields are consumed through DCN MPC register definitions and constructors in the DCN31 resource path. For ABM, `dcn31_resource.c` builds `abm_regs[]`, `abm_shift`, and `abm_mask`, then creates per-pipe ABM objects via `dmub_abm_create()`.

## State And Data Effects

- The header itself has no mutable state and performs no reads or writes.
- Consumers use these constants to update hardware register state for color processing, LUT memory programming, output compositor routing, CSC/denorm behavior, RMU memory power, ABM PWM/backlight control, luma statistics, histogram collection, ACE parameters, and double-buffered update/lock control.
- MPCC OGAM3 state represented here includes RAM bank A/B region metadata, start/end slopes and bases, RGB offsets, and gamut-remap coefficients. These fields affect post-blend/output gamma and per-MPCC color remapping.
- MPC OUT state represented here selects output mux sources, enables or disables rate/flow-control behavior, controls denormalization clamp ranges, and programs output color-space-conversion matrices.
- RMU0/RMU1 state represented here controls shaper LUT index/data writes, region segmentation, 3D LUT addressing and read/write mode, output normalization, RGB offsets, and memory-power control/status.
- ABM state represented here includes current/target/user PWM levels, duty-cycle limits, ABM enable/bypass controls, sample-rate counters, per-frame update locks, IPCSC coefficient selection, ACE thresholds/slopes, HGLS read-progress/missed-frame bits, luma statistics, histogram bin controls, and histogram results.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes this file and uses it to initialize DCN31 `mpc_shift`, `mpc_mask`, `abm_shift`, and `abm_mask`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h` is the paired offset header. This chunk supplies bit positions and masks, but not MMIO offsets or base indices.
- MPC consumers rely on register/mask-list macros in files such as `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.h` and `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn32/dcn32_mpc.h`; the visible field names must match those token-pasting lists where used.
- ABM consumers rely on `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_abm.h`, which defines `ABM_DCN302_REG_LIST`, `ABM_MASK_SH_LIST_DCN30`, `struct dce_abm_shift`, and `struct dce_abm_mask`.
- Runtime MMIO semantics depend on the generic AMD display register helpers and on hardware/firmware sequencing outside this header, including DMUB ABM control paths and MPC color-management programming paths.
- Sibling generated headers for nearby ASICs, such as `dcn_3_1_5_sh_mask.h`, carry similar blocks; they are useful for pattern comparison but are not interchangeable with this DCN 3.1.2 contract.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A single wrong shift or mask can silently program the wrong bits in a hardware register while still compiling cleanly.
- Shift/mask pairs must agree. For example, a field shifted to bit `0x10` must have a mask covering the same bit window; mismatches would corrupt adjacent fields.
- Token-pasted macro names are API names. Renaming a register prefix, field name, instance number, or suffix breaks consumers even if the numeric value is unchanged.
- Repeated instance blocks must stay instance-consistent. ABM0, ABM1, and ABM2 use parallel field layouts; copying fields between instances with the wrong prefix can direct a per-pipe operation to the wrong ABM block.
- Some generated field names are historically named by block rather than instance, such as `ABM2_DC_ABM1_*`; this is expected and should not be normalized manually.
- Lock, update-pending, readback, and missed-frame clear bits share high register bits in several ABM registers. Incorrect masks here can cause timing-sensitive update behavior, stale readbacks, or unintended clearing of status bits.
- RMU and MPCC LUT region definitions have dense repeated patterns for regions 0-33. Region-pair ordering and RAMA/RAMB bank distinction are essential for LUT programming.
- This chunk is not a standalone parse unit. It begins after earlier `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_18_19` shift definitions and ends before the `ABM2_DC_ABM1_LS_SAMPLE_RATE` mask definitions.

## Unresolved Cross-Chunk References

- Lines before 24990 contain the beginning of `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_18_19` and earlier MPCC OGAM3 control, LUT, RAMA start/end/offset, and region definitions.
- Lines after 27516 contain the `_MASK` half of `ABM2_DC_ABM1_LS_SAMPLE_RATE`, the remaining ABM2 histogram/bin/result fields, likely further ABM instances or later display blocks, and the closing part of the generated header.
- The paired offset definitions for every register in this chunk are outside this file in `dcn_3_1_2_offset.h`; absolute MMIO addresses cannot be resolved from this chunk alone.
- The field lists used by actual consumers are outside the chunk. Some fields visible here may exist for generated completeness even if current DCN31 code initializes only a subset into runtime structs.
- Hardware semantics such as valid enum values, required write ordering, latch timing, and LUT programming protocol are not encoded in this header and must be recovered from MPC/ABM implementation code or ASIC documentation.
