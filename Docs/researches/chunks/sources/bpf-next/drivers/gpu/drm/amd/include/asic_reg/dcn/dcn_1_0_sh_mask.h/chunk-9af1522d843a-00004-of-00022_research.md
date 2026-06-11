## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`

This chunk is a generated-style DCN 1.0 register bitfield header for AMD display hardware. It contains only preprocessor constants, mainly `...__SHIFT` and `..._MASK` pairs, grouped by `addressBlock` comments. Its purpose is to let low-level DRM/DC code pack and unpack hardware register fields without hardcoding bit positions in driver logic.

Important visible symbol groups:
- `MCIF_WB1_*`, `WBIF0_*`, `WBIF1_*`, `MMHUBBUB_*`, `MCIF_*`: writeback, MMHUBBUB/VGA interface, QoS, P-state, clock-gating, soft-reset, and memory-power fields.
- `DC_PERFMON5_*`, `DC_PERFMON6_*`, `DC_PERFMON7_*`, `DC_PERFMON8_*`: repeated performance monitor control/state/count-value fields for multiple IP blocks; notable fields include event selection, run/stop gating, interrupt ack/status, and high/low counter value splits.
- `AZF0STREAM*`, `AZF0ENDPOINT*`, `AZF0INPUTENDPOINT*`, `AZALIA_*`, `AZ_CLOCK_CNTL`, `AZALIA_F0_*`: HDA/Azalia audio codec/controller/stream/endpoint programming, including DTO, DMA snoop/isochronous controls, CRC measurement, power state, and port connectivity overrides.
- `DCHUBBUB_SDPIF_*`, `DCHUBBUB_RET_PATH_*`, `DCHUBBUB_ARB_*`, `DCHUBBUB_*`: hubbub memory aperture, MARC relocation windows, arbitration watermarks A-D, self-refresh/DRAM clock change controls, CRC capture, global timer, VTG control, power/reset/clock fields.
- `HUBP0_*`, `HUBPREQ0_*`, `HUBPRET0_*`, `CURSOR0_*`: one display pipe’s surface, tiling, viewport, request scheduling, VM protection/page-table, flip/pacing, DET buffer, read-line interrupts, and hardware cursor programming.

Dependencies and integration role:
- This header depends on companion register-address headers elsewhere in the DCN register set; by itself it does not identify register MMIO addresses.
- Driver code using it will typically combine values as `((x << FIELD__SHIFT) & FIELD_MASK)` and extract fields with mask/shift inverses.
- The repeated per-instance naming (`WBIF0/1`, `AZF0STREAM0..15`, `HUBP0`, `DC_PERFMON5..8`) shows it is part of the hardware programming ABI surface for multiple sub-blocks, likely consumed by common register access macros and per-IP register tables.

Risks and sharp edges visible in the chunk:
- This is mechanically repetitive, so copy/paste or generation mismatches are the main maintenance risk; consumers must use the exact instance-specific macro names.
- Many fields use full-width masks like `0xFFFFFFFFL`; callers must ensure proper integer width when composing values.
- Several related control/status/ack fields are split across multiple registers (`*_INT_STATUS`, `*_ACK`, hi/low address halves, hi/low counter halves), so programming order matters in calling code even though that order is not expressed here.
- VM/aperture, TMZ, DCC, and memory power controls are security/stability sensitive; misprogramming these fields would affect address translation, compression metadata handling, or protected memory behavior.

Study notes:
- Treat each `addressBlock` as a hardware IP submodule boundary.
- The most reusable pattern in this file is the uniform `REGISTER__FIELD__SHIFT` / `REGISTER__FIELD_MASK` convention.
- The `HUBPREQ0_*` area is especially important for understanding DCN fetch timing: it exposes pitches, surface/meta addresses, flip control, TTU/QoS, VM context, blank/vblank timing, and per-line delivery parameters.
- The `DCHUBBUB_ARB_*` watermarks and `MCIF_WB*_NB_PSTATE_*` fields are key when tracing bandwidth, self-refresh, and memory clock/P-state behavior.
- This chunk is only a partial view of the header, so conclusions should stay limited to bitfield definitions, not full block coverage.
