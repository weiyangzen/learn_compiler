# Chunk Research: chunk_97c296d49fab_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: `42186-44572`

## Scope

This chunk is a generated DCN 3.6 register shift/mask header slice. It exports C preprocessor constants only; there are no functions, structs, runtime branches, or storage definitions. The constants describe bit positions (`__SHIFT`) and bit masks (`_MASK`) for Display Core DIO/DCIO, DP AUX, DDC/I2C, perfmon, UNIPHY, stream mapper, and GPIO register fields.

The line range starts in the middle of `DP_AUX2_AUX_INTERRUPT_CONTROL` and ends in the middle of `DC_GPIO_GENLK_MASK`, so both boundary register groups have unresolved fields in adjacent chunks.

## APIs And Exports

The public surface is the set of `#define` macros consumed by AMDGPU/DC register access helpers. Naming follows the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the low bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the fully shifted 32-bit field mask.
- Some field names already end in `MASK`, yielding generated names such as `AUX_SW_DONE_MASK_MASK` and `PERFCOUNTER_OFF_MASK_MASK`; these are literal field names, not accidental duplicate suffixes.

Major exported register families in this chunk:

- Partial `DP_AUX2` definitions: interrupt-control tail, software and link-service status/data, DPHY TX/RX control/status, GTC sync control/error/status, and PHY wake control.
- Full `DP_AUX3` and `DP_AUX4` blocks for the same AUX control surface: `AUX_CONTROL`, `AUX_SW_CONTROL`, `AUX_ARB_CONTROL`, `AUX_INTERRUPT_CONTROL`, `AUX_SW_STATUS`, `AUX_LS_STATUS`, `AUX_SW_DATA`, `AUX_LS_DATA`, DPHY controls/status, GTC sync controls/status, and PHY wake control.
- `DIO_DPIA_MUX0..3_DIO_DPIA_MUX_CONTROL` selectors for DPIA data-link routing.
- `DC_I2C_*` definitions for I2C control, arbitration, interrupts, software status, DDC1-DDC5 hardware status/speed/setup, transaction descriptors 0-3, data, EDID detect, and read-request interrupt control.
- DIO miscellaneous registers: DCN status, scratch registers, DP ALPM wake interrupt state, memory power status/control, DIO clock gates, power management, HDMI RX status timer, PSP interrupt status/clear, DIO enable status, and link A-F encoder selection.
- `DIG0..4_STREAM_MAPPER_CONTROL` link target fields.
- `DC_PERFMON18_*` perf counter and perfmon control/status/value fields.
- DCIO core registers: generic outputs, clock/ref clock controls, UNIPHY lane inversion/crossbar controls, write-command delay, pinstraps, spare/intercept/pattern-generator controls, GSL genlock/swaplock pad controls, and soft reset controls.
- DCIO chip GPIO registers: generic GPIO mask/A/EN/Y, DDC1-DDC5 mask/A/EN/Y, DDCVGA mask/A/EN/Y, and the first part of GENLK mask fields.

## Control Flow

There is no executable control flow. The effective flow is compile-time symbol expansion in downstream C code:

1. A consumer includes this header, normally together with a matching address header for DCN 3.6 registers.
2. Register helper macros or functions select a register name and one or more field macros from this file.
3. The `__SHIFT` and `_MASK` constants are used to pack, update, extract, poll, or acknowledge MMIO bitfields.

The file order mirrors hardware address blocks. Repeated instance blocks (`DP_AUX3`/`DP_AUX4`, DDC1-DDC5, DIO links A-F, DIG0-DIG4, UNIPHY A-E) imply table-driven or instance-indexed consumers elsewhere, but this chunk itself only exposes per-instance macro names.

## State Model

The macros describe hardware state rather than software-owned state:

- AUX state includes enable/reset bits, HPD selection, arbitration ownership between software and DMCU, software/link-service request and done bits, RX timeout/overflow/protocol-error status, reply byte counts, CP IRQ/update bits, DPHY timing/status fields, GTC sync lock/error state, and PHY wake handshake bits.
- I2C/DDC state includes transfer start/reset/transaction count, arbitration/abort flags, interrupt/ack/mask bits for software and hardware DDC engines, per-DDC EDID detect status, bus speed prescale/setup timing, transaction read/write/start/stop/count fields, data byte access, and read-request interrupt status.
- DIO/DCIO state includes clock gating, power/reset status, memory power controls, HDMI timer interrupts, PSP interrupt payload/status, encoder/link target routing, stream-to-link mapping, UNIPHY lane inversion/crossbar output enables, pinstrap-derived capabilities, generated output controls, and soft-reset controls.
- GPIO state includes mask, output value (`_A`), output enable (`_EN`), and readback (`_Y`) registers for generic, DDC, VGA DDC, and partial GENLK/swaplock pads. DDC mask registers also expose AUX pad mode/polarity, hardware pull-down allowance, receive state, and drive-strength fields.
- Perfmon18 state includes event selection, counted value selection, increment/run/interrupt modes, counter state selectors, high/low value reads, interrupt status/ack bits for counters 0-7, and perfmon control/status fields.

## Dependencies

This chunk depends on the broader generated ASIC register ecosystem:

- Matching register address definitions are expected in a sibling DCN 3.6 address header; this file only supplies field positions and masks.
- Downstream AMD display code likely uses common register helpers such as field pack/update/read macros that assume each `__SHIFT` has a matching `_MASK`.
- Hardware semantics come from the DCN 3.6 register specification. The header does not encode access type, reset values, write-one-to-clear behavior, or valid enumerations beyond bit widths.
- The repeated block structure depends on consistent generator naming across AUX, DDC, DIG, DIO, DCIO, UNIPHY, GPIO, and perfmon instances.

No local includes, typedefs, functions, or data symbols are introduced in this line range.

## Risks And Edge Cases

- Boundary risk: line `42186` starts after earlier `DP_AUX2_AUX_INTERRUPT_CONTROL` shifts, so a reader of only this chunk sees a partial register definition. The missing leading fields are in the previous chunk.
- Boundary risk: line `44572` stops before the remaining `DC_GPIO_GENLK_MASK` masks and before the related `DC_GPIO_GENLK_A/EN/Y` registers, so GENLK/swaplock GPIO coverage is incomplete here.
- Generated duplicate-looking names such as `*_MASK_MASK` and aliases such as `AUX_SW_USE_AUX_REG_REQ`/`AUX_SW_PENDING_USE_AUX_REG_REQ` sharing the same shift/mask are easy to misread during manual edits. They should be treated as hardware field aliases unless verified against the generator/spec.
- Several register families are repeated with only an instance number or link letter changed. Manual modifications would be high-risk because a single mismatched shift or mask can silently corrupt unrelated hardware fields.
- Masks are 32-bit `L` suffixed constants. Consumers must avoid assumptions about signedness on unusual host ABIs, though kernel builds normally provide the expected 32-bit register handling.
- This header does not define field value enums. Callers must know valid encodings for selectors such as HPD select, AUX arbitration priority/status, stream link targets, encoder type, UNIPHY crossbar source, perfmon selections, and DDC timing fields.
- Interrupt and acknowledge fields appear side by side for AUX, I2C, perfmon, PSP, ALPM, and HDMI timer state. Correct write semantics cannot be inferred from masks alone and must come from hardware docs or existing driver access patterns.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the start of `DP_AUX2_AUX_INTERRUPT_CONTROL` and the preceding `DP_AUX2_AUX_CONTROL`, `AUX_SW_CONTROL`, and `AUX_ARB_CONTROL` context.
- Next chunk: needed for the rest of `DC_GPIO_GENLK_MASK`, plus subsequent GENLK GPIO value/enable/readback definitions and any following GPIO/register blocks.
- Whole-file context: required to confirm include guards, generator provenance comments, address-header pairing, and whether every `__SHIFT` in this chunk has the expected corresponding `_MASK` across chunk boundaries.
- Driver usage context: required to identify which macros are actively used by DC AUX, DDC/I2C, link encoder, GPIO, perfmon, and power-management code paths.
