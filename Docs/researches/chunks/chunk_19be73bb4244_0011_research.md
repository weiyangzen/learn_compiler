# Chunk Research: chunk_19be73bb4244_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 24620-27146

## Scope

This chunk is a generated-style slice of the DCN 3.0.3 register shift/mask header. It defines C preprocessor constants for bit offsets and masks in AMD display-controller hardware registers. There are no functions, structs, enums, storage objects, inline helpers, conditionals, or executable statements in this range.

The range contains 2,106 `#define` lines across 2,527 source lines. It starts in the middle of the `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_0_1` definition and ends in the middle of the `RESPONSE_INTERRUPT_COUNT` definition. Within those boundaries it covers the tail of MPCC OGAM0, all MPCC OGAM1 field masks, MPC configuration and output color-space conversion fields, RMU shaper and 3D LUT fields, two DC performance-monitor blocks, HPO top clock control, two ABM blocks, and the beginning of the HDA CORB/RIRB command-response register fields.

## APIs And Data Defined

The exported API is a global macro namespace with the generated naming scheme:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset of a field within its register.
- `<REGISTER>__<FIELD>_MASK`: already-shifted mask for the same field.

Major visible register groups:

- `MPCC_OGAM0_*`: completion of RAM B region descriptors for OGAM0 regions 0-33 and gamut-remap coefficient format, mode/current-state, and active/B-bank matrix coefficient fields. The first two macros in this chunk belong to a register whose comment and first field are before line 24620.
- `MPCC_OGAM1_*`: full MPCC output-gamma block for OGAM1, including OGAM control flags, LUT index/data/control, RAM A and RAM B per-channel start/end/offset controls, 34 region descriptors per RAM bank, gamut-remap coefficient format, gamut-remap mode/current-state, and 3x4 matrix coefficient pairs for A and B banks.
- `MPC_*` configuration fields: clock control, soft reset, CRC control/selection/results, performance monitor event selection, bypass background color, host-read control, DPP pending status, misc pending status, vupdate lock sets 0/1, and DWB0 mux selection.
- `MPC_OUT*` OCSC fields: output mux selection, denormalization control/clamps for two outputs, global CSC coefficient format, per-output CSC mode, and A/B coefficient-bank matrix pairs for outputs 0 and 1.
- `MPC_RMU*`: RMU control and memory power control, RMU0 shaper control, offsets/scales, LUT index/data/write mask, RAM A/RAM B shaper endpoint and region descriptors, 3D LUT mode/index/data/read-write controls, and 3D LUT output normalization and per-channel offsets.
- `DC_PERFMON15_*` and `DC_PERFMON16_*`: performance counter event selection, counted-value selection, increment mode, hardware run/stop controls, counter state readout for counters 0-7, perfmon state/report count, interrupt status/ack/control fields, and high/low counter readout.
- `HPO_TOP_CLOCK_CONTROL`: HPO clock enable, clock-gate disable, and dynamic clock-gating disable fields.
- `ABM0_*` and `ABM1_*`: backlight PWM levels, duty-cycle bounds, PWM update/sample/lock controls, ABM control and IPCSC coefficient selection, ACE offset/slope and threshold fields, HGLS read-progress and lock/update controls, histogram/gain and luma-statistics controls/readbacks, sample-rate controls, histogram bin shift configuration, 24 histogram result registers, and BL master lock.
- HDA AZ controller fields at the end: CORB write/read pointer, CORB control/status/size, RIRB lower/upper base address, RIRB write pointer, and the first shift macro for `RESPONSE_INTERRUPT_COUNT`.

Common field layout patterns include 16-bit packed pairs at bits 0 and 16, 9-bit LUT offsets with 3-bit segment counts in region descriptor registers, 18- or 19-bit PWL base/offset values, 10-bit luma thresholds, 24-bit counters/results, full 32-bit data/readback masks, and high-bit lock/reset/status fields.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated address-block and register order:

1. Finish part of the already-open MPCC OGAM0 RAM B region table.
2. Define the complete MPCC OGAM1 output-gamma and gamut-remap field surface.
3. Define MPC configuration, OCSC output, RMU, and MPC performance-monitor fields.
4. Define HPO top clock-control and HPO performance-monitor fields.
5. Define ABM0 and ABM1 backlight/adaptive brightness fields.
6. Begin HDA AZ controller CORB/RIRB command-response fields and stop inside `RESPONSE_INTERRUPT_COUNT`.

Runtime sequencing is supplied by AMD display driver code that includes this generated header, combines these field macros with offset macros, and performs MMIO through register helper APIs.

## State And Data Effects

This file slice has no direct state effects. It does not access MMIO, allocate memory, mutate driver state, acquire locks, or emit executable code.

The constants indirectly affect hardware state when consumers use them to compose register writes or decode register reads. The hardware surfaces represented here include MPCC output gamma LUTs and region tables, gamut-remap matrices, MPC clock/reset/CRC/pending/lock state, output mux and CSC state, RMU shaper and 3D LUT state, performance-monitor counters and interrupts, HPO clock gating, ABM PWM/backlight and histogram/luma state, and HDA CORB/RIRB command-response DMA pointers.

## Dependencies

Visible and inferred dependencies:

- The matching offset header for DCN 3.0.3 supplies register-address macros for these field definitions.
- AMDGPU display code normally consumes these macros through DCN register tables and helper patterns such as `REG_SET`, `REG_UPDATE`, `REG_GET`, and related field-list macros.
- Register instance mappings outside this header connect logical blocks such as MPCC OGAM0/1, MPC output 0/1, RMU0, DC_PERFMON15/16, ABM0/1, HPO, and HDA AZ controller to the generated macro names.
- The source depends on generated ASIC register metadata; it does not encode semantic enum names, reset values, reserved-bit rules, write-one-to-clear behavior, timing constraints, or polling requirements.
- Consumers must preserve consistency between this shift/mask header, the corresponding offset header, and any per-ASIC register tables. A mismatch can compile successfully while targeting the wrong bit field or register instance.

## Risks And Invariants

- Boundary risk: line 24620 starts after the comment and first field shift for `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_0_1`. The region 0 LUT-offset shift and all masks for this register are split across the previous chunk and this chunk.
- Boundary risk: line 27146 defines only `RESPONSE_INTERRUPT_COUNT__N_RESPONSE_INTERRUPT_COUNT__SHIFT`; its mask and subsequent HDA RIRB/control/status/size and immediate-command fields are after this chunk.
- Macro correctness depends on exact prefix, register, field, bank, channel, and instance naming. Copy-like repetitions across OGAM0/OGAM1, RAM A/RAM B, output 0/1, ABM0/ABM1, and perfmon 15/16 can hide one-character mistakes until runtime.
- Region descriptor registers are sparsely packed: two regions share a register, with LUT offsets at bits 0 and 16 and segment counts at bits 12 and 28. Callers must use the masks rather than assuming dense packing.
- Several registers place writable request fields beside current/status/readback fields, such as gamut-remap current mode, CSC modes, pending-status fields, performance-monitor states, ABM read-progress/status, and HDA pointer reset/status bits.
- Lock/update fields appear throughout the ABM and vupdate-lock groups. Misusing lock bits can stall or desynchronize double-buffered hardware updates.
- Performance monitor status and ack fields share nearby bit positions. Incorrect use of ack masks can drop interrupts or leave status asserted.
- HDA CORB/RIRB pointer and DMA-enable masks are narrow hardware protocol fields; consumers must not write unmasked values into reserved high bits.
- Full-width masks such as `0xFFFFFFFFL` and high-half masks such as `0xFFFF0000L` require register helpers to mask input values before shifting, or adjacent packed fields can be overwritten.
- This global macro namespace assumes only compatible ASIC-family generated headers are included in a translation unit. Mixing incompatible generated headers risks duplicate names or silently wrong layouts.

## Unresolved Cross-Chunk References

- The start of `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_0_1`, including the register comment and `MPCC_OGAM_RAMB_EXP_REGION0_LUT_OFFSET__SHIFT`, is before line 24620.
- Earlier MPCC OGAM0 controls, LUT accessors, RAM A descriptors, RAM B start/end/offset controls, and part of RAM B region 0/1 are outside this chunk.
- `RESPONSE_INTERRUPT_COUNT__N_RESPONSE_INTERRUPT_COUNT_MASK` and the remaining HDA AZ controller RIRB/control/status/size and immediate-command fields continue after line 27146.
- Later file content, the final include-guard close, and any additional address blocks are outside the requested line range.
- The numeric meanings of mode/select fields, legal LUT programming order, lock/update sequencing, performance-monitor interrupt policy, ABM sampling behavior, HDA DMA protocol sequencing, and reset/default values are not encoded in this macro slice and must be resolved from consumer code or hardware documentation.
