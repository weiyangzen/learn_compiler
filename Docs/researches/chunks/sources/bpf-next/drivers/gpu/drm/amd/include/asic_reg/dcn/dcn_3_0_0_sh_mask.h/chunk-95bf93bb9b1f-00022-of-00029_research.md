## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`

This chunk is a register bitfield mask/shift header for AMD DCN 3.0 display hardware. It defines `__SHIFT` and `__MASK` macros only, so its purpose is ABI-stable MMIO field description rather than logic. The visible portion covers DSC encoder instances `DSCC2` through `DSCC5`, associated perfmon blocks `DC_PERFMON23` through `DC_PERFMON27`, and DWB/writeback control blocks.

Important symbol groups:
- `DSCCx_DSCC_PPS_CONFIG15`..`22`: DSC Picture Parameter Set rate-control range packing, especially `RANGE_MIN_QP*`, `RANGE_MAX_QP*`, and `RANGE_BPG_OFFSET*`. These are the core compression-tuning fields.
- `DSCCx_DSCC_CONFIG*`, `STATUS`, `INTERRUPT_CONTROL_STATUS`: slice layout, ICH behavior, double-buffer state, and overflow/underflow interrupt enables/status.
- `DSCCx_DSCC_MEM_POWER_CONTROL`, squared-error / max-abs-error / rate-buffer fullness registers: power-state control plus debug/telemetry counters.
- `DSC_TOPx_*` and `DSCCIFx_*`: per-instance top-level clock/debug gates and input interface format/geometry configuration.
- `DC_PERFMON2x_*`: generic performance counter programming model reused across display sub-blocks; fields select events, run/stop gating, counter-off sources, interrupt status/ack, and readback.
- `DWB_*`: display writeback enable, memory power, frame-capture windowing, CRC generation, output formatting, overflow reporting, and host read throttling.
- `DWB_OGAM_*` and `DWB_GAMUT_REMAP*`: writeback color pipeline programming, including gamut remap matrices and OGAM LUT/RAM segment layout.

Dependencies and integration role:
- These macros are consumed by low-level DRM/AMDGPU display code that reads/writes MMIO registers; by convention callers combine address definitions from companion register-offset headers with these `SHIFT`/`MASK` macros.
- The numbering is instance-specific: `DSCC3_*`, `DSCC4_*`, `DSCC5_*` are structurally parallel but bind to different hardware blocks. The same applies to `PERFMON23`..`27`.
- This file is effectively part of the hardware/software contract. Any driver code, tracing tool, or firmware-adjacent utility that programs DCN 3.0 registers depends on these exact field widths and bit positions.

Risks:
- The chunk is highly repetitive, so the main maintenance hazard is instance mix-up: using `DSCC4_*` masks with `DSCC3` register addresses, or pairing the wrong perfmon block number with the wrong unit.
- Many fields are packed bitfields with non-byte-aligned widths, especially DSC PPS/QP/BPG fields; incorrect masking or failure to shift before OR-ing would silently corrupt hardware programming.
- Several counters expose full-width `0xFFFFFFFFL` masks and 16-20 bit subfields; callers must use types wide enough for register math and avoid sign-extension bugs.
- Interrupt/status registers mix sticky status bits, enable bits, and ack bits in one word; write-modify-write mistakes are likely if callers do not isolate fields carefully.
- This chunk starts mid-file and ends mid-definition, so any conclusions must stay limited to visible macros only.

Study notes:
- Read the DSC blocks as a repeated template: `TOP` (clock/debug) -> `DSCCIF` (input formatting) -> `DSCC` (compression/PPS/state) -> `PERFMON`.
- `PPS_CONFIG0`..`14` define global DSC stream parameters; `15`..`22` continue the RC range table. That split is important when tracing how software loads a full DSC PPS payload.
- `DWB` is broader than simple capture enable: it includes crop/window control, CRC validation, overflow diagnostics, output quantization, gamut remap, and OGAM LUT programming, so it is a full writeback/display-postprocess block.
- The visible naming strongly suggests generated register descriptions; treat edits here as hardware-spec synchronization work, not hand-tuned source logic.
