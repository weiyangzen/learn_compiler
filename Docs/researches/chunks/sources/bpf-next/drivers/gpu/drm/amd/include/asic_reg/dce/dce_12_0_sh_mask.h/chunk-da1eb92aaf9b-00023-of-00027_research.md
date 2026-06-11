## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`

This chunk is a generated-style register bitfield header for AMD DCE 12.0 display/audio hardware. It contains only `#define` constants for bit `__SHIFT` and `__MASK` values, so its role is to let driver code assemble, extract, acknowledge, and poll MMIO register fields without hardcoding bit positions.

Purpose and visible areas:
- `DSI1_DISP_DSI_*` defines MIPI DSI1 control/status fields: LP/HS timeouts, PHY timing, EOT packet handling, BIST, interrupt masking, clock gating/status, command/DENG FIFOs, TE control, lane state, and command-memory power control.
- `DPRX_SD0_*` and `DPRX_SD1_*` define DisplayPort receiver stream-decoder fields for stream enable, MSA/VBID capture, line/frame counters, MSE slot timing, pixel format, deframing/majority-vote errors, SDP/audio FIFO status, and measured totals.
- `DC_PERFMON10_*` defines performance-monitor control: event selection, counted-value mode, start/stop gating, interrupt state/ack, and 64-bit counter readout split across HI/LOW/CVALUE registers.
- `COMP_EN_CTL`, `COMP_EN_DFX`, and `ZCAL_FUSES` expose impedance/comparator calibration controls and fused calibration values.
- `dce_dc_azdec`, `dce_dc_azstream[0..7]_azdec`, `azf0stream[0..15]_streamind`, and `AZF0ENDPOINT0_*` cover the Azalia/HDA audio controller, DMA rings, stream descriptors, latency counters, and codec/HDMI-DP endpoint capability/control registers.

Important symbols/configuration patterns:
- Naming is systematic: `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`; some status/ack fields also have paired aliases like `*_STAT`, `*_AK`, and `*_CLR`.
- DSI interrupt/error handling is especially dense. `DSI1_DISP_DSI_ERROR_INTERRUPT_MASK` and `DSI1_DISP_DSI_INTERRUPT_CTRL` enumerate masking and ack/status bits for ECC/CRC faults, FIFO over/underflow, timeout conditions, and calibration/DMA completion.
- DPRX blocks expose protocol-observable state rather than control-heavy logic: `MSA*`, `VBID`, `CURRENT_LINE`, `*_DEFRAMING_ERROR`, `SDP_*`, and measured timing totals are useful for debugging link training/stream decode issues.
- Azalia stream descriptors use repeated per-stream register layouts: control/status, link position, cyclic buffer length, last valid index, FIFO size, stream format, and BDL base addresses. The repetition implies shared helper code should be table-driven rather than hand-coded per stream.
- Endpoint definitions are HDMI/DP-audio oriented: converter format, stream/channel IDs, digital converter flags, sink info, audio descriptors, multichannel enable, lipsync, HBR, unsolicited response, and IEC 60958 channel-status override fields.

Dependencies and integration role:
- This header depends only on the C preprocessor, but practically it is coupled to companion register-address headers and register read/modify/write helpers elsewhere in the AMD DRM driver.
- The constants are ABI-relevant for hardware programming: wrong values would misprogram display, DP RX decode, perf counters, or HDA audio DMA/codec behavior.
- The repeated address-block structure suggests upstream code indexes hardware instances (`SD0`/`SD1`, `AZSTREAM0`..`7`, `AZF0STREAM0`..`15`) while reusing the same field semantics.

Risks:
- This chunk is partial: it starts mid-definition and ends mid-symbol, so some adjacent fields are missing.
- The header has many similarly named macros, including awkward generated names such as `*_MASK_MASK`; confusing a field mask with an interrupt-mask field is easy.
- Status/ack/clear bits often share the same bit position with different semantic names; callers must know whether a write is level-sensitive, W1C, or mask control from surrounding driver code, not from this header alone.
- Repeated per-instance blocks invite copy/paste mistakes in consumer code if instance selection is not centralized.
- Width/packing assumptions matter for split registers like perf counters and base addresses; incorrect composition would silently break telemetry or DMA setup.

Study notes:
- Read this file as a hardware map, not business logic: cluster by `// addressBlock:` comments first, then inspect field families inside each block.
- For DSI, focus on the control-flow path: clock enable -> FIFO setup -> timeout/error masks -> interrupt ctrl -> lane/TE status.
- For DPRX, track the observability path: stream enable -> MSA/VBID -> error/status -> SDP/audio payload.
- For Azalia, separate concerns into controller rings (`CORB`/`RIRB`), DMA streams (`AZSTREAM*`), latency instrumentation (`AZF0STREAM*`), and codec endpoint programming (`AZF0ENDPOINT0_*`).
