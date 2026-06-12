# Chunk Research: chunk_79290fb56305_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 37365-39709

## Scope

This chunk is a middle slice of the generated AMD DCN 2.0 register shift/mask header. It contains only preprocessor constants for hardware register bit fields: 2,180 visible `#define` lines, including 1,083 `__SHIFT` symbols and 1,097 `_MASK` symbols across 148 visible register names.

The slice starts inside the `DP_AUX0_AUX_SW_STATUS` register-field family, after earlier shift definitions for that register have already begun in the previous chunk. It then covers the remainder of the `DP_AUX0` AUX field definitions, complete repeated `DP_AUX1` through `DP_AUX5` AUX blocks, and the beginning of the `DIG0` digital transmitter/audio/HDMI field definitions. The range ends inside `DIG0_AFMT_GENERIC_2`, before the final byte mask for that register and before later `DIG0` generic packet fields.

## APIs And Data Defined

The public API surface is macro-only. Consumers include this header and refer to symbols with the generated form:

- `<REGISTER>__<FIELD>__SHIFT`: the bit position for a register field.
- `<REGISTER>__<FIELD>_MASK`: the bit mask for the same field.

No functions, typedefs, structs, storage objects, inline helpers, or enum values are defined in this chunk. The constants are part of the compile-time hardware interface used by AMDGPU/DCN register access code.

Visible register families include:

- `DP_AUX0`: completion of `AUX_SW_STATUS`, then `AUX_LS_STATUS`, `AUX_SW_DATA`, `AUX_LS_DATA`, DPHY TX/RX controls and status, GTC sync control/error/controller/status fields, and `AUX_PHY_WAKE_CNTL`.
- `DP_AUX1` through `DP_AUX5`: complete repeated AUX register blocks for control, software control, arbitration, interrupts, software and link-service status/data, DPHY timing/status, GTC sync, and PHY wake control.
- `DIG0_DIG_*`: front-end control, output CRC control/result, clock/test/random pattern controls, and FIFO status.
- `DIG0_HDMI_*`: metadata packet control, generic packet controls, HDMI control/status, audio packet control, ACR/VBI packet controls, infoframe controls, general control, double-buffer control, and generic packet line selectors.
- `DIG0_AFMT_*`: audio format controls, ISRC payload/status fields, MPEG infoframe fields, and generic packet header/data byte fields.
- `DIG0_DME_CONTROL`: dynamic metadata engine enable, stream type, HUBP requestor, and metadata double-buffer status/control fields.

The chunk marks address-block transitions for `dce_dc_dio_dp_aux1_dispdec` through `dce_dc_dio_dp_aux5_dispdec`, then `dce_dc_dio_dig0_dispdec`. `DP_AUX0` began in an earlier address block before this chunk.

## Control Flow

There is no runtime control flow in this line range. The effective flow is compile-time and data-driven:

1. A driver source file or generated register definition layer includes this header.
2. Register helper macros combine these shift and mask constants with register offsets from sibling ASIC register headers.
3. Driver code reads, writes, polls, acknowledges, or updates MMIO registers by applying the relevant `_MASK` and `__SHIFT` definitions.

The hardware behavior implied by the names includes AUX transaction sequencing, interrupt acknowledgement/masking, GTC sync lock/error reporting, HDMI packet scheduling, audio/infoframe packet formatting, CRC/test-pattern setup, FIFO observation, and metadata double-buffer handoff. The actual branch logic and ordering for those operations live in DCN/AMDGPU source files outside this generated header.

## State And Data Effects

The chunk has no direct mutable software state and no side effects. It describes bit layouts for mutable display-engine hardware state that is changed elsewhere through MMIO.

Important state domains represented here:

- AUX channel transaction state: request/done bits, reply byte counts, timeout/overflow/error flags, hot-plug disconnect detection, receive framing errors, arbitration status, link-service updates, and CP IRQ reporting.
- AUX channel data windows: software and link-service data bytes, indexes, read/write selection, and auto-increment control.
- AUX PHY timing: TX reference selection/rate/divider, precharge/OE timing, RX start/receive windows, transition filtering, threshold allowances, phase detection lengths, timeout length/multiplier, and TX/RX status timing.
- AUX GTC synchronization: enablement, impedance calibration, lock acquisition/maintenance parameters, retry/error thresholds, lock complete/lost/timeout/error flags, phase-adjust status, controller state, and sync status counters.
- Digital transmitter state: DIG front-end reset/clock/OTG selection, CRC controls/results, test/random pattern configuration, FIFO fullness/overflow/underflow flags, HDMI enable/deep-color/packet-state bits, and HDMI status conditions.
- Packet/audio metadata state: HDMI generic packet lines, infoframe enable/update bits, audio layout/channel/HBR fields, ISRC byte payloads, MPEG info payloads, audio format generic header/data bytes, and DME metadata double-buffer ownership.

Repeated instance families are a core invariant. The `DP_AUX1` through `DP_AUX5` blocks mirror the same field structure with only the instance prefix changed. Consumers can rely on instance-specific macro names while using common AUX programming logic.

## Dependencies

- Depends on the C preprocessor and normal kernel header inclusion semantics.
- Pairs with sibling DCN 2.0 offset/base-address headers that define register addresses; this file only defines field positions and masks.
- Consumed by AMDGPU DRM display/DCN register-access helpers, commonly through generated register lists and read-modify-write helpers that expect matching `__SHIFT` and `_MASK` names.
- Field semantics depend on AMD DCN 2.0 hardware documentation or the upstream register database used to generate this header.
- Correct runtime behavior depends on callers using these constants with the matching DCN 2.0 ASIC register offsets. Reusing them with another generation or instance map would target incorrect bits.

## Risks And Invariants

- Shift/mask consistency is critical: each `<REGISTER>__<FIELD>__SHIFT` must match the low set bit of `<REGISTER>__<FIELD>_MASK`, and the mask width must match the hardware field width.
- Repeated AUX instance blocks create copy/generation drift risk. A single incorrect `DP_AUXn` field can affect only one connector/AUX engine, which may make failures hardware-port-specific.
- Several fields are interrupt, acknowledgement, clear, reset, double-buffer, arbitration, or enable bits. Incorrect masks can acknowledge the wrong event, leave interrupts masked, force stale packet metadata, or corrupt transaction ownership.
- Boundary risk is present at both ends: the chunk begins after the `DP_AUX0_AUX_SW_STATUS` family has already started and ends before `DIG0_AFMT_GENERIC_2` is complete.
- Many masks use `L`-suffixed hex constants, including high-bit masks such as `0x80000000L` and `0xE0000000L`. This is normal for generated kernel register headers, but mechanical type changes can alter diagnostics or signedness assumptions on some hosts.
- The file is generated hardware metadata with little inline semantic documentation. Literal correctness is best validated against the generator/source register database, not by local style review.

## Unresolved Cross-Chunk References

- The beginning of `DP_AUX0_AUX_SW_STATUS` is in the previous chunk; only its trailing shifts and all masks are visible here.
- The address block and early `DP_AUX0` registers before `AUX_SW_STATUS` are outside this chunk.
- `DIG0_AFMT_GENERIC_2__AFMT_GENERIC_BYTE11_MASK` and the subsequent `DIG0_AFMT_GENERIC_3` through later packet controls continue in the next chunk.
- The include guard opening/closing and the rest of the generated header are outside this range.
- Register offsets, base indices, and higher-level DCN register helper macros are not visible in this chunk and must be joined from sibling ASIC register headers and AMDGPU/DCN source.
- Runtime call sites that use these AUX, HDMI, AFMT, DME, and DIG macros are outside this range, so this chunk cannot confirm the exact sequencing or polling logic used by the driver.
