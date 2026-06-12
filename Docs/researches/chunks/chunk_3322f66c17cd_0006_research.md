# Chunk Research: chunk_3322f66c17cd_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 12388-14904

## Scope

This chunk is a generated AMD DCN 3.1.6 register shift/mask header slice. It contains preprocessor constants only; there are no C functions, structs, storage definitions, or executable statements. The API surface is the macro namespace consumed by AMDGPU DC register programming code.

The range starts in the tail of the `CURSOR0_1` DMDATA definitions, immediately after the `DMDATA_STATUS` shifts that were defined before this chunk. It then covers DC perfmon instance 8, full HUBP/HUBPREQ/HUBPRET/cursor/perfmon blocks for pipe instances 2 and 3, and the beginning of DPP0 conversion, cursor conversion, scaler, and color-management definitions. It ends inside `CM0_CM_POST_CSC_C13_C14`, before the final mask for that register appears in a later chunk.

## APIs And Data Defined

- Defines 2,114 `#define` macros in this line range: 1,056 `__SHIFT` macros and 1,058 `_MASK` macros. The mismatch is caused by chunk boundaries: leading `CURSOR0_1_DMDATA_STATUS` masks are included without their shifts, and the ending `CM0_CM_POST_CSC_C13_C14` register is not complete in this chunk.
- Provides 358 visible register comment sections and 15 address-block comments.
- Continues `CURSOR0_1` DMDATA status/software-control/data fields, including `DMDATA_DONE`, `DMDATA_UNDERFLOW`, `DMDATA_UNDERFLOW_CLEAR`, software update/repeat/size, and software data payload masks.
- Defines `DC_PERFMON8`, `DC_PERFMON9`, and `DC_PERFMON10` fields for perfcounter event selection, counted value selection/type, increment/run-enable modes, hardware stop/count-off selection, interrupt enable/status/ack fields, counter active state, perfmon state/report count, current-value high/low reads, and read selector fields.
- Defines complete repeated `HUBP2` and `HUBP3` hub pipe configuration fields for surface format, rotation, mirroring, alpha plane enable, address and tiling config, primary/secondary viewport start/dimension registers, request-size configuration, hubp control, clock control, VMPG config, debug registers, and DCFCLK/DPPCLK measurement windows.
- Defines complete repeated `HUBPREQ2` and `HUBPREQ3` request-side fields for surface pitch, VMID, primary/secondary luma/chroma addresses, metadata addresses, surface control, flip control, flip interrupts, in-use and earliest-in-use addresses, expansion mode, TTU/QoS controls, DMDATA VM control, VM aperture and L1 TLB control, blank offsets, destination/prefetch/vblank/flip/nominal timing, per-line delivery, cursor request settings, frequency conversion, DRQ limits, and memory power control/status.
- Defines `HUBPRET2` and `HUBPRET3` return-side fields for DET enable/size, crossbar source, swap pending, memory power control/status, read-line controls, read-line values, and vblank/read-line interrupt status/clear/enable bits.
- Defines `CURSOR0_2` and `CURSOR0_3` fields for cursor enable/control, mode, 2x magnification, pitch, line-per-chunk, surface address, size, position, hot spot, stereo behavior, destination offset, cursor memory power, DMDATA address/control/QoS/status, and DMDATA software injection.
- Defines `CNVC_CFG0` fields for surface pixel format, format expansion/conversion, clamping, alpha and crossbar control, fixed-point conversion bias/scale, color keyer control/components, alpha LUT, pre-dealpha, pre-CSC modes and coefficients, coefficient format, pre-degamma, and pre-realpha.
- Defines `CNVC_CUR0` cursor conversion fields for cursor format/mode/expansion/clamp control, cursor color entries, and floating-point scale/bias.
- Defines `DSCL0` scaler and line-buffer fields for coefficient RAM selection/data, scaler mode and taps, DSCL control, 2-tap control, manual replication, horizontal/vertical scale ratios and initial phases for luma/chroma/bottom fields, black color, update pending, autocal, overscan, OTG blanking, recout/MPC dimensions, line-buffer data format, memory partitioning, vertical counters, scaler memory power/status, output buffer control, and output buffer memory power state.
- Starts `CM0` color-management fields for bypass/update pending, post-CSC mode/current mode, and the first post-CSC coefficient pair registers.

## Control Flow

There is no direct control flow in this chunk. All behavior is implicit through macro expansion in other driver code.

At runtime, AMD display code typically selects DCN 3.1.6 register tables for the ASIC, combines companion register-offset macros with these shift/mask constants, and uses register access helpers to pack values into MMIO writes or extract values from MMIO reads. Surface programming paths use the HUBP/HUBPREQ/HUBPRET macros for fetch, timing, VM, flip, and return behavior. Cursor and DMDATA paths use the cursor macros for address, position, format, QoS, metadata, and software data programming. Diagnostics and performance paths use perfmon fields to select events, start or stop counters, read values, and acknowledge interrupts. DPP paths use CNVC/DSCL/CM macros for format conversion, scaling, line-buffer configuration, and color transforms.

## State And Data Effects

- The chunk declares no memory and mutates no C state by itself.
- The constants indirectly control hardware state when consumed by register accessors. Incorrect shifts or masks can redirect a write to the wrong bit field or decode stale/wrong status from hardware.
- Many fields are stateful hardware controls or status bits: flip pending/interrupt fields, DMDATA done/fault/underflow fields, perfmon active/interrupt/ack fields, memory power force/disable/status fields, update-pending fields, read-line/vblank interrupt fields, and scaler/color-management update fields.
- Address-related fields are split across low/high registers and luma/chroma or primary/secondary variants. Consumers must pair the correct low/high and plane-specific registers.
- Repeated instance numbering is semantically important. `HUBP2` and `HUBP3`, `HUBPREQ2` and `HUBPREQ3`, `CURSOR0_2` and `CURSOR0_3`, and `DC_PERFMON9` and `DC_PERFMON10` have parallel layouts but refer to distinct hardware instances.
- Several masks cover full 32-bit data words or high-order register bits. Callers need unsigned-width-safe packing and readback logic.

## Dependencies

- Depends on companion DCN 3.1.6 register offset headers for the actual MMIO addresses matching these register names.
- Depends on AMDGPU DC register helper macros and generated register lists that expect the `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming convention.
- Depends on the hardware register database that generated this file. This header does not encode access permissions, legal enumerations, reset values, write-one-clear behavior, or sequencing requirements.
- Depends on higher-level DC code for legal values for fields such as pixel format, rotation, tiling mode, VMID, QoS mode, flip mode, expansion mode, cursor mode, coefficient format, scaler mode, and CSC mode.
- The visible address-block comments tie these constants to hub pipe, hub request, hub return, cursor, perfmon, converter, scaler, and color-management hardware domains.

## Risks And Invariants

- This file is hardware ABI data; manual edits are high risk because bad constants can compile successfully while causing display corruption, VM faults, missed interrupts, power-state errors, or broken diagnostics.
- Within complete register sections, every field should have both a shift and mask. The apparent mismatch in this chunk is a line-range artifact, not necessarily a file-level defect.
- Parallel instance blocks should remain synchronized unless the hardware database intentionally differs by instance. The visible HUBP2/HUBP3, HUBPREQ2/HUBPREQ3, HUBPRET2/HUBPRET3, and cursor/perfmon blocks are structurally repeated.
- Fields named `STATUS`, `CLEAR`, `ACK`, `INT`, `PENDING`, `FORCE`, `DIS`, and `MEM_PWR` are behaviorally sensitive. Misuse can clear pending events, fail to clear interrupts, disable clock or memory domains, or misreport power state.
- Surface and metadata address fields must not be mixed between primary/secondary, luma/chroma, current/in-use, and earliest-in-use variants.
- Scaler and color-conversion fields represent fixed-point ratios, coefficients, phases, and packed color components. Incorrect widths or shifts can cause subtle image quality failures rather than obvious compile-time errors.
- The chunk begins and ends inside logical generated blocks, so isolated validation cannot prove completeness of `CURSOR0_1_DMDATA_STATUS` or `CM0_CM_POST_CSC_C13_C14`.

## Unresolved Cross-Chunk References

- Lines before 12388 contain the start of `CURSOR0_1_DMDATA_STATUS`, including the matching shifts for the masks visible at the beginning of this chunk.
- Lines after 14904 contain the remainder of `CM0_CM_POST_CSC_C13_C14` and likely subsequent `CM0` post-CSC coefficient definitions.
- Companion register address definitions are outside this chunk and must be resolved from the matching DCN 3.1.6 offset headers.
- Driver call sites that use these masks and shifts are outside this chunk, so exact programming sequences for flips, VM/TLB setup, DMDATA handling, cursor updates, perfmon sampling, scaler setup, CNVC conversion, and CM post-CSC updates remain cross-file dependencies.
- Legal enum values and hardware sequencing rules are not visible here and must be obtained from AMD DC code, generated register metadata, or hardware documentation.
