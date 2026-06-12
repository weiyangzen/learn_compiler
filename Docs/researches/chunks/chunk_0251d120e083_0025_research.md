# Chunk Research: chunk_0251d120e083_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`  
Line range: 59791-62251

## Scope

This chunk is a generated AMD DCN 4.2 register shift/mask header slice. It contains preprocessor constants only; there are no C functions, structs, branches, loops, or runtime allocations in the chunk itself. The constants are hardware ABI data used by display driver register helper macros to pack, unpack, update, and poll memory-mapped DCN registers.

The line window begins inside the tail of the `DC_PERFMON22_PERFCOUNTER_STATE` definitions, completes the `DC_PERFMON22` control/value register fields, fully covers MPCC MCM instances 0 and 1 for color-management registers, and starts MPCC MCM instance 2 shaper RAM A definitions before ending mid-family.

## APIs and Exported Constants

The "API" exposed by this chunk is a large set of `#define` names with the standard generated shape:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset used when encoding or extracting a register field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the field in a 32-bit register value.

`DC_PERFMON22` fields in this chunk cover:

- Counter state continuation for counters 4-7 from `DC_PERFMON22_PERFCOUNTER_STATE`, including `PERFCOUNTER_CNTn_STATE` and `PERFCOUNTER_STATE_SELn`.
- `DC_PERFMON22_PERFMON_CNTL`: `PERFMON_STATE`, report count, count-off boolean logic, interrupt enable/status/ack fields.
- `DC_PERFMON22_PERFMON_CNTL2`: count-off interrupt type, perfmon clock enable, and run-enable start/stop selectors.
- `DC_PERFMON22_PERFMON_CVALUE_INT_MISC`: per-counter interrupt status and ack bits for counters 0-7 plus high bits of the current counter value.
- `DC_PERFMON22_PERFMON_CVALUE_LOW`, `DC_PERFMON22_PERFMON_HI`, and `DC_PERFMON22_PERFMON_LOW`: full-width low/current values, high value, and read-select fields.

The dominant export area is the `dce_dc_mpc_mpcc_mcm*_dispdec` address blocks for MPCC MCM color-management hardware:

- `MPCC_MCM0_*` from lines 59869-60950.
- `MPCC_MCM1_*` from lines 60953-62034.
- `MPCC_MCM2_*` begins at line 62037 and continues only through `MPCC_MCM2_MPCC_MCM_SHAPER_RAMA_REGION_32_33` shifts and most masks before the chunk ends.

For MCM0 and MCM1, the chunk defines complete shift/mask groups for:

- Shaper LUT control, RGB offsets/scales, LUT index/data, write enable mask, RAM A and RAM B PWL region programming.
- 3D LUT mode, index/data, 30-bit data path, read/write control, output normalization, and RGB output offset/scale.
- 1D LUT control, index/data, write/read control, RAM A and RAM B start/end/slope/base/offset registers, and paired region descriptors from 0/1 through 32/33.
- First and second gamut remap coefficient format/mode registers and packed matrix coefficient pairs `C11_C12`, `C13_C14`, `C21_C22`, `C23_C24`, `C31_C32`, and `C33_C34` for coefficient banks A and B.
- `MPCC_MCM*_MPCC_MCM_MEM_PWR_CTRL` fields for shaper, 3DLUT, and 1DLUT memory power force/disable/low-power mode/state.
- 3DLUT fast-load select and status fields, including done, soft underflow, and hard underflow bits.

## Control Flow

There is no direct runtime control flow in this chunk. Control flow is indirect through consumers that use these constants with AMD display register helper macros such as `REG_SET`, `REG_SET_2`, `REG_SET_4`, `REG_UPDATE`, `REG_UPDATE_2`, `REG_GET`, and `REG_WAIT`.

Observed consumers in the repository include `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn42/dcn42_mpc.h`, which maps representative `MPCC_MCM0_*` masks and shifts into MPC field tables via `SF(...)`. Runtime MPC code then uses those field tables when programming color blocks. Similar historical consumers exist under `dcn32`, where code powers MCM memories on/off, polls memory power state, selects LUT RAM A/B, writes 1D LUT and shaper LUT payloads, writes PWL region registers, and programs 3D LUT and gamut-remap fields.

The practical flow is:

1. `dcn_4_2_0_sh_mask.h` provides register field constants for DCN 4.2.
2. DCN 4.2 display modules include the generated header and build register tables.
3. MPC color-management code selects an MPCC index, chooses a RAM bank or mode, and uses the generated shifts/masks to compose register writes.
4. Hardware state is observed through `*_CURRENT`, `*_MEM_PWR_STATE`, interrupt status, perfmon value, and fast-load status fields.

## State

This chunk describes hardware state, not software-owned state.

Important state categories represented here:

- Perfmon state: enable/state, report-count, clock-enable, count-off interrupt configuration/status/ack, selected counter values, read select, and per-counter interrupt latches.
- Shaper LUT state: active/current shaper mode, selected LUT mode, host write controls, RGB fixed-point offsets/scales, RAM A/B PWL start/end/region layout.
- 3D LUT state: mode/current mode, size, RAM selection, 30-bit enable, write-enable mask, read-select, packed data registers, output normalization, output offsets/scales, and fast-load completion/underflow flags.
- 1D LUT state: active/current mode and selected RAM, PWL-disable flag, host write/read controls, RGB channel writes, RAM A/B region definitions, endpoint slope/base/offset controls.
- Gamut remap state: coefficient format, active/current modes, and matrix coefficient banks A/B for first and second remap stages.
- Memory power state: force/disable/low-power mode/state for shaper, 3DLUT, and 1DLUT memories on MCM0 and MCM1.

Most fields are repeated per MPCC MCM instance. The constants for MCM0 and MCM1 use identical field layouts, suggesting indexed hardware blocks where register addresses vary by instance but bit layouts stay stable.

## Dependencies

The chunk depends on the generated register model for DCN 4.2. Its constants must agree with the address header and with the tables in DCN 4.2 display code:

- Included by DCN 4.2 modules such as `display/dc/resource/dcn42/dcn42_resource.c`, `display/dc/irq/dcn42/irq_service_dcn42.c`, `display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`, `display/dmub/src/dmub_dcn42.c`, and GPIO translation/factory code.
- Consumed through MPC register table macros in `display/dc/mpc/dcn42/dcn42_mpc.h`.
- Uses the broader AMD display register-helper convention where fields from `*_sh_mask.h` populate shift/mask structs and register helper macros apply them to MMIO writes and reads.

Cross-generation comparisons visible through repository search show analogous definitions in DCN 2.x, 3.x, 4.1, and 4.2 headers. That repetition is useful for spotting generated drift but is not itself a runtime dependency.

## Risks

- These values are hardware ABI constants. A wrong shift or mask can silently program the wrong bits, corrupting display color processing, memory power state, perfmon behavior, or interrupt handling.
- The shaper, 1DLUT, and 3DLUT region macros are highly repetitive. Copy-generation errors are plausible, especially in paired region registers where each register packs two region offsets and two segment counts.
- Some field names are reused across many instance-prefixed registers. Consumers often map only one instance prefix, such as `MPCC_MCM0_*`, into generic arrays. Any mismatch between instance register addresses and shared masks would be hard to diagnose from compile-time checks alone.
- Several fields are status or ack bits. Using a status mask as an ack mask, or writing an ack bit with the wrong polarity, could lose interrupts or leave stale interrupt state.
- Memory power fields affect LUT RAM availability. Incorrect `*_MEM_PWR_FORCE`, `*_MEM_PWR_DIS`, or `*_MEM_PWR_STATE` masks could make subsequent LUT programming time out or race powered-down memory.
- The chunk ends while defining `MPCC_MCM2_MPCC_MCM_SHAPER_RAMA_REGION_32_33`, so validating MCM2 completeness requires the next chunk.

## Unresolved Cross-Chunk References

- The first eight lines are a continuation of `DC_PERFMON22_PERFCOUNTER_STATE`; counters 0-3 and the register comment/header are in the previous chunk.
- Address and base-register definitions are outside this file or in earlier generated address headers. This chunk only provides field shifts and masks.
- Full MCM2 coverage is incomplete in this chunk. The next chunk is needed for the final `MPCC_MCM2_MPCC_MCM_SHAPER_RAMA_REGION_32_33` mask and the rest of MCM2 shaper RAM B, 3DLUT, 1DLUT, gamut remap, memory power, and fast-load definitions.
- Later MPCC MCM instances, if present for this ASIC, are not visible in this chunk.
- The chunk does not show the `dcn42_mpc.h` register address arrays or runtime code that decides which MCM instance is programmed for a given pipeline; those consumers must be consulted in merged per-file or cross-file research.
