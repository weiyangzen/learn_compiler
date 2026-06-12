# Chunk Research: chunk_f3e24d1a6e2b_0016

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 37232-39610

## Scope

This chunk is a generated-style register field header for DCN 3.0.0 display I/O blocks. It exports C preprocessor constants only: every field is represented as a `...__SHIFT` macro and a matching `..._MASK` macro. There are no functions, structs, enums, data definitions, or executable control flow in this range.

The chunk begins inside the `DP_AUX2_AUX_GTC_SYNC_CONTROLLER_STATUS` field set, then covers:

- Tail of `dce_dc_dio_dp_aux2_dispdec`: `DP_AUX2_AUX_GTC_SYNC_STATUS` and `DP_AUX2_AUX_PHY_WAKE_CNTL`.
- Complete `dce_dc_dio_dp_aux3_dispdec`, `dce_dc_dio_dp_aux4_dispdec`, and `dce_dc_dio_dp_aux5_dispdec` AUX register field/mask families.
- `dce_dc_dio_dig0_vpg_vpg_dispdec` VPG0 generic packet, GSP update, ISRC, MPEG info, and memory power fields.
- `dce_dc_dio_dig0_afmt_afmt_dispdec` AFMT0 audio/video infoframe, IEC 60958, CRC, ramp, packet, source, status, and memory power fields.
- `dce_dc_dio_dig0_dme_dme_dispdec` DME0 control and memory-control fields.
- `dce_dc_dio_dig0_dispdec` DIG0 front-end, HDMI, AFMT bridge, TMDS, digital back-end, lane, and disable fields.
- Start of `dce_dc_dio_dp0_dispdec`: DP0 link, video stream, DPHY, CRC, fast training, secondary data packet, framing, audio M/N, timestamp, and partial `DP0_DP_SEC_PACKET_CNTL` fields.

## APIs And Exports

The public API surface is the macro namespace consumed by AMDGPU DC register access helpers. The naming convention is stable and machine-friendly:

- `REGISTER__FIELD__SHIFT` gives the bit position for extracting or inserting a field.
- `REGISTER__FIELD_MASK` gives the field mask in the register value.
- Register prefixes identify instance and functional block, for example `DP_AUX3_`, `DP_AUX4_`, `DP_AUX5_`, `VPG0_`, `AFMT0_`, `DIG0_`, and `DP0_`.

The AUX3-AUX5 blocks are nearly identical repeated instances. Each provides fields for:

- AUX top-level enable/reset/HPD/mode detection and calibration controls.
- Software AUX transaction launch, data FIFO indexing, byte counts, and status.
- Link-service AUX status and data.
- AUX arbitration between software and DMCU clients, including duplicated aliases where request and pending-request share the same bit.
- Interrupt status, acknowledge, and mask bits for software AUX completion, link-service completion, and GTC sync events.
- DPHY TX/RX timing, timeout, symbol-period, and state fields.
- GTC sync control, error thresholds, controller status/acknowledge bits, transfer status, and PHY wake control.

The VPG0 block exports generic-packet access and data fields, frame-update and immediate-update controls for generic packet slots 0 through 14, generic status, memory power, ISRC, and MPEG info fields.

The AFMT0 block exports HDMI/DP audio formatting fields: VBI and audio packet controls, audio infoframe bytes, IEC 60958 channel-status/control words, CRC generation/result, ramp generator controls, status, source control, and memory power fields.

The DME0 block exports dynamic metadata enable/mode/line/repeat/control-version fields and memory shutdown/deep-sleep fields.

The DIG0 block exports HDMI and TMDS-oriented field macros including metadata packet controls, HDMI control/status, ACR control and N values, generic HDMI packet slot controls 0 through 14, double-buffer status/lock/disable controls, TMDS control characters and DC balancer settings, digital front-end/back-end enables, CRC/test-pattern fields, FIFO state, lane enable, and force-disable.

The DP0 block begins display-port link field macros for link count/rate, pixel format, MSA metadata, stream timing, DPHY training/symbol/CRC/fast-training, secondary packet enablement, secondary packet framing, audio M/N registers and readbacks, timestamp mode, and the beginning of secondary audio packet control.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is compile-time inclusion: driver source includes this header, then uses the macros in register read/modify/write paths. Runtime sequencing is imposed by external code that programs the registers. The macro order follows hardware block order rather than C execution order:

1. Finish AUX2 GTC sync field definitions from the previous chunk.
2. Define full AUX instances 3, 4, and 5 in repeated register order.
3. Move into DIG0 companion packet/audio/metadata blocks: VPG0, AFMT0, DME0, and DIG0.
4. Enter DP0 link and secondary packet field definitions, ending mid-register-family at `DP0_DP_SEC_PACKET_CNTL`.

## State Model

No C storage is declared here. The represented state lives in hardware registers. Important state categories visible in this chunk include:

- AUX transaction state: `*_DONE`, `*_REQ`, timeout state, overflow, HPD disconnect, invalid start/stop/sync, reply byte count, NACK, and arbitration status.
- AUX link-service state: link-service completion, request state, CP IRQ, updated/update-ack bits, data byte/index fields.
- AUX PHY and timing state: TX/RX active/state, half-symbol period, precharge lengths, receive windows, thresholds, timeout lengths, transition filters, and PHY wake pending/ack bits.
- AUX GTC synchronization state: enable, calibration interval, lock acquisition/maintenance periods, retry/threshold controls, lock complete/lost/timeout, critical/max error indicators, ack bits, controller state, and transfer status.
- VPG packet state: selected packet-data index, packet data bytes, per-slot frame/immediate update requests and pending bits, generic conflict/ready status, memory power gates, ISRC data, and MPEG info bytes.
- AFMT audio state: packet send/continue flags, audio layout, channel count/coding info, sample size/frequency, IEC 60958 control bytes, CRC enable/continue/done/result, ramp parameters, and memory power gates.
- DIG0/HDMI state: HDMI scrambling/deep-color/keepout/error fields, VBI/audio/infoframe/generic packet scheduling, double-buffer pending/taken/lock state, ACR N/CTS values and status, TMDS control/DC-balance data, FIFO underflow/overflow state, output CRC/test-pattern state, and lane enable/force-disable state.
- DP0 link/secondary-packet state: lane/rate selection, stream enable/start/stop, steering FIFO mode, MSA fields, DPHY training/scrambler/CRC/fast-training state, secondary packet enables, audio mute/collision bits, framing widths/positions, audio M/N values, timestamp mode, and partial secondary ASP packet control.

## Dependencies

This header depends on external register address definitions and register access helpers elsewhere in the AMDGPU DC code. The macros in this chunk provide only bit positions and masks; they must be paired with register offsets from companion files such as the corresponding `*_offset.h` or register list headers for DCN 3.0.0.

Downstream code is expected to use standard AMD register-field helper patterns, for example field extraction, field insertion, or `REG_UPDATE`-style macros that combine a register address with these `__SHIFT` and `_MASK` names. The correctness of those helpers depends on exact macro spelling and on the one-to-one relationship between shift and mask definitions.

The hardware semantics are defined by DCN 3.0.0 ASIC register specifications, not by this file. For fields that are write-one-to-clear, acknowledge bits, pending bits, aliases, or read-only status, this header does not encode access policy.

## Risks

- Because this is generated register metadata, a single incorrect shift or mask silently corrupts hardware programming. There is no type safety or compile-time validation that a mask matches its shift width.
- The chunk has repeated AUX3-AUX5 definitions. Copy/paste or generator template drift could create instance-specific errors that look visually valid.
- Several fields intentionally share bit positions and masks under different names, such as `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ`. Consumers must know whether they are reading status, writing a request, or acknowledging ownership.
- `*_ACK`, `*_CLR`, `*_PENDING`, and `*_MASK_MASK` naming is easy to misuse. For example interrupt mask fields and interrupt status fields can be adjacent and similarly named.
- The line range starts and ends inside larger register families. Any analysis of full AUX2 GTC sync behavior or full DP0 secondary packet programming needs adjacent chunks.
- The macros use `L`-suffixed constants and assume 32-bit register values. Consumers should avoid sign-extension or width assumptions when composing values in wider integer types.
- This header does not document reset values, read/write permissions, reserved bits, side effects, ordering requirements, or register locking requirements. Those details must come from hardware docs or the driver code using the fields.

## Unresolved Cross-Chunk References

- Lines before 37232 contain the beginning of `DP_AUX2_AUX_GTC_SYNC_CONTROLLER_STATUS`; this chunk only contains its final `_MASK` entries before `DP_AUX2_AUX_GTC_SYNC_STATUS`.
- Earlier chunks likely define complete AUX0-AUX2 register field sets. This chunk shows AUX3-AUX5 repetition but cannot prove whether all AUX instances are identical across the file.
- Lines after 39610 continue `DP0_DP_MSE_RATE_CNTL`, `DP0_DP_MSE_RATE_UPDATE`, and the rest of the DP0 display-port register family. The `DP0_DP_SEC_PACKET_CNTL` block is visible only through `DP_SEC_ASP_CHANNEL_COUNT_OVERRIDE_MASK`.
- Register address offsets, default values, and register access wrappers are outside this chunk. Any merged report should connect these sh/mask macros to offset definitions and actual AMDGPU DC programming code.
