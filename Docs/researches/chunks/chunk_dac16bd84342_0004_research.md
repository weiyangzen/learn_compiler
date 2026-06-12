# Chunk Research: chunk_dac16bd84342_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 7170-9808

## Scope

This chunk is a slice of the generated DCN 3.0.0 register shift/mask header. The file is protected by `_dcn_3_0_0_SH_MASK_HEADER` and contains compile-time preprocessor constants only. There are no C functions, structs, enums, conditionals, or executable statements in this range.

The chunk starts in the middle of the `DC_PERFMON4_PERFMON_CNTL` register field list: line 7170 is a shift definition for `PERFMON_CNTOFF_INT_EN`, while the register comment and earlier fields are before the requested range. The chunk ends at the beginning of `DC_PERFMON6_PERFCOUNTER_CNTL`; its later `DC_PERFMON6_PERFCOUNTER_CNTL2`, `DC_PERFMON6_PERFCOUNTER_STATE`, and related fields continue after line 9808.

The visible content is organized by generated `// addressBlock:` comments and register-name comments. The largest covered families are Azalia/HD Audio, DCHUBBUB, DCN VM context programming, HUBP/HUBPREQ/HUBPRET plane fetch programming, cursor and DMDATA programming, and DC performance-monitor blocks.

## APIs And Data Defined

The public API of this chunk is a large set of `#define` constants with names of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants encode the bit positions and masks used by AMD display register helpers. The range contains 2,056 visible `#define` lines. Most registers expose paired shift and mask constants; consumers combine them through field-list macros such as `SF`, `HUBP_SF`, `HUBBUB_SF`, `HWS_SF`, `TF_SF`, and `IPP_SF`, then use register helpers such as `REG_SET`, `REG_UPDATE`, or DMUB register-field sequences to program hardware.

Major register groups visible in this range:

- Tail of `DC_PERFMON4`: performance monitor control, count-value interrupt/status fields, high/low counter reads, and count-value low fields.
- `AZF0ENDPOINT0` through `AZF0ENDPOINT7`: Azalia codec endpoint index/data field layouts.
- `AZALIA_*` controller/root fields: audio DTO, clock gating, DMA snoop/isochronous controls, cyclic-buffer sync, payload capabilities, input/output CRC controls, memory-power controls, codec root/function controls, audio port connectivity, and GTC group offsets.
- `AZF0STREAM8` through `AZF0STREAM15`: Azalia stream index/data field layouts.
- `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7`: input endpoint index/data field layouts.
- `DCHUBBUB_SDPIF`, `DCHUBBUB_RET_PATH`, and main `DCHUBBUB`: system aperture/VM address fields, pipe security-level fields, memory-power controls/status, return-path DCC configuration, CRC controls, arbitration/watermark controls, surface-check addresses, VTG controls, soft reset, clock control, timeout status, performance-measurement fields, and FMON fields.
- `DC_PERFMON5`: DCHUBBUB performance counter and monitor fields.
- `DCN_VM_CONTEXT0` through `DCN_VM_CONTEXT15`: per-context page-table depth, block-size, base/start/end address fields, plus default address and fault-control/status/address fields.
- `HUBP0`: surface configuration, tiling, viewport, request-size, control, clock, VM page config, and measurement-window fields.
- `HUBPREQ0`: surface pitch and addresses, meta-surface addresses, flip/surface-control fields, interrupt/status fields, TTU/QoS and prefetch timing fields, VM/DMDATA controls, vblank/flip/nominal delivery parameters, cursor settings, and memory-power controls/status.
- `HUBPRET0`: return-path control, memory-power controls/status, read-line windows, read-line interrupts/status, and read-line values.
- `CURSOR0_0`: cursor enable/mode/pitch/size/position/hot-spot/stereo fields, cursor memory-power fields, and DMDATA address/control/QoS/status/software-data fields.
- Start of `DC_PERFMON6`: HUBP performance counter control fields through `PERFCOUNTER_OFF_MASK__SHIFT`.

## Control Flow

There is no local control flow. This header contributes constants that are folded into downstream code at compile time.

Runtime control flow is indirect and lives in consumers. DCN 3.0 display code includes this header in files such as `dmub_dcn30.c`, `irq_service_dcn30.c`, `hw_translate_dcn30.c`, `hw_factory_dcn30.c`, `dcn30_clk_mgr.c`, and `dcn30_resource.c`. More general display blocks also refer to the same register-field names through family-specific mask/shift tables:

- HUBP code lists fields such as `HUBPREQ0_DCSURF_SURFACE_PITCH`, `HUBP0_DCSURF_SURFACE_CONFIG`, and `CURSOR0_0_CURSOR_CONTROL`.
- HUBBUB code lists and updates `DCHUBBUB_ARB_DF_REQ_OUTSTAND` and related watermark/arbitration fields.
- VMID code lists `DCN_VM_CONTEXT0_CNTL` page-table fields.
- DCE/DCN HW sequencer resource code lists `AZALIA_AUDIO_DTO` and its DTO module field.
- DMUB command structures mirror cursor-control fields for firmware-assisted cursor updates.

When those consumers execute, register helpers read the mask/shift metadata and compose memory-mapped register values. This chunk itself cannot branch, validate input values, serialize hardware access, acknowledge interrupts, or handle errors.

## State And Data Effects

The chunk defines no mutable software state. It allocates no storage, exports no linker symbols, performs no I/O, and has no direct side effects.

The constants affect hardware state indirectly wherever register helpers use them to write fields. Important affected state includes:

- Azalia audio controller state: DTO timing, DMA snoop/isochronous behavior, payload capabilities, codec power/reset controls, CRC measurement, and memory-power settings.
- DCHUBBUB state: VM aperture addresses, security levels, return-path DCC behavior, arbitration watermarks, clock/reset controls, timeout detection, CRC capture, and performance measurement.
- DCN VM state: page-table base/start/end programming for contexts 0-15 and fault-reporting/default-address behavior.
- HUBP/HUBPREQ/HUBPRET state: surface format/tiling, viewport geometry, pitch/address programming, flip synchronization and interrupts, QoS/prefetch timing, line-read interrupts, and memory-power modes.
- Cursor/DMDATA state: cursor enable/mode/address/size/position/hot spot/stereo programming, cursor memory power, and DMDATA update/underflow/software-data controls.
- Perfmon state: counter event selection, count value selection, run/stop behavior, interrupts, status, and counter readback packing.

Because these macros define bit encodings rather than values written directly by this file, invalid runtime values are not constrained here. Downstream callers must ensure field values fit the masks and obey hardware sequencing rules.

## Dependencies

This chunk depends only on C preprocessor semantics and the surrounding include guard. It has no local include dependencies.

External dependencies visible from the repository:

- Register-access frameworks depend on names matching the generated `REGISTER__FIELD` convention. For example, `FD(reg_field)` in DMUB register helpers expands through stored shift/mask tables, and DC register field-list macros use token pasting to reference these constants.
- The matching DCN 3.0.0 register offset/address header supplies register addresses; this shift/mask header supplies field layouts. Consumers need both address and field metadata to safely program a register.
- DCN 3.0 display initialization, IRQ, GPIO, clock, and resource files include `dcn_3_0_0_sh_mask.h` directly.
- Cross-generation headers reuse many same logical field names, but bit widths can differ by ASIC generation. This chunk is specifically the DCN 3.0.0 contract and should not be substituted blindly with DCN 3.0.1, 3.0.2, 3.1.x, 3.5.x, or 4.x layouts.

## Risks And Invariants

- This is generated hardware-description data. Manual edits can desynchronize the driver from the ASIC register database and from sibling offset headers.
- The macro namespace is flat. A renamed, duplicated, or missing field macro can fail builds broadly or, worse, make a field-list macro bind to the wrong generation's assumptions.
- Bit masks and shifts must remain paired. A correct mask with an incorrect shift, or vice versa, can silently corrupt adjacent hardware fields.
- Chunk boundaries split logical register groups. `DC_PERFMON4_PERFMON_CNTL` starts before this range, and `DC_PERFMON6_PERFCOUNTER_CNTL` continues after this range.
- Many fields describe security, VM, memory-power, DMA, fault, interrupt, and underflow behavior. Incorrect definitions can affect isolation, fault attribution, power sequencing, scanout stability, audio behavior, or interrupt clearing.
- Repeated indexed families are prone to generator or copy errors: Azalia endpoints 0-7, streams 8-15, input endpoints 0-7, DCN VM contexts 0-15, DCHUBBUB DCC config pairs 0-11, VTG0-5 controls, and HUBPREQ surface/address pairs.
- Some field names themselves contain `MASK`, such as `PERFCOUNTER_OFF_MASK`; tooling that naively classifies macros by substring can miscount or misclassify shift definitions.
- Field widths vary across generations and sometimes across related registers. Consumers should not infer widths from similar names in other DCN headers.
- Interrupt/status/ack/clear fields appear in perfmon, DCHUBBUB timeout, HUBPREQ flip, HUBPRET read-line, and DMDATA groups. Write-one-to-clear or acknowledge semantics are not documented in this chunk and must be verified in hardware programming code or register specs.

## Unresolved Cross-Chunk References

- The full `DC_PERFMON4_PERFMON_CNTL` register definition begins before line 7170.
- The rest of `DC_PERFMON6` after `PERFCOUNTER_OFF_MASK__SHIFT` is after line 9808.
- Matching register offset definitions are outside this source file, so this chunk alone does not identify MMIO addresses.
- The generated source database or scripts that produced these constants are not present in the requested range.
- Runtime users that program Azalia, DCHUBBUB, DCN VM, HUBP/HUBPREQ/HUBPRET, cursor, DMDATA, and perfmon registers are outside this chunk; this range shows the field encodings but not the ordering, locking, delay, polling, or error-handling rules for programming those fields.
