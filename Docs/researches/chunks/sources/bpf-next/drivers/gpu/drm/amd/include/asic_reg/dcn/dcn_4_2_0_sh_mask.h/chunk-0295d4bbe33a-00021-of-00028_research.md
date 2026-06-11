## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.2.0 register bitfield header. It defines C preprocessor constants for register field shifts and masks, using the convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The visible content is entirely macro metadata, not executable logic.

Purpose: provide bit packing/unpacking definitions for AMD display hardware register programming. Driver code can combine these masks and shifts with register addresses from companion headers to configure display compression, writeback, performance counters, DisplayPort stream/link/symbol encoders, metadata packets, audio packets, ALPM, and DPHY behavior.

Important visible register groups:

- `DSCC3_DSCC_*`: DSC compressor configuration and diagnostics.
  - `DSCC_PPS_CONFIG8` through `DSCC_PPS_CONFIG22` describe DSC picture parameter set fields such as BPG offsets, initial/final offsets, flatness QP, RC model size, buffer thresholds, and range QP/BPG offset tables.
  - `DSCC_MEM_POWER_CONTROL*` controls DSC memory low-power state, force, disable, and state reporting.
  - Error/stat fields include squared error lower/upper values for R/Y, G/Cb, B/Cr, max absolute errors, output buffer fullness, rate buffer model fullness, and debug bus/data selectors.

- `DC_PERFMON20_*` and `DC_PERFMON21_*`: display performance monitor register fields.
  - Define event selection, counter value selection, increment modes, run enable, restart, interrupts, active status, counter state, report count, count-off interrupt handling, high/low counter values, and per-counter interrupt status/ack fields.
  - `20` appears tied to the DSC/perfmon address block; `21` appears tied to writeback/perfmon in the visible comments.

- `DWB_*`: display writeback control.
  - Clock/memory power: `DWB_ENABLE_CLK_CTRL`, `DWB_MEM_PWR_CTRL`.
  - Frame capture/cropping: `FC_MODE_CTRL`, `FC_FLOW_CTRL`, `FC_WINDOW_START`, `FC_WINDOW_SIZE`, `FC_SOURCE_SIZE`.
  - Update and CRC: `DWB_UPDATE_CTRL`, `DWB_CRC_CTRL`, masks and values for RG/BA CRC.
  - Output formatting and flow diagnostics: `DWB_OUT_CTRL`, MMHUBBUB backpressure counters, host read rate control, overflow status/counter, soft reset, debug control/data.
  - Color pipeline fields include HDR multiplier, gamut remap coefficients A/B, OGAM mode/select, LUT index/data/control, and many OGAM RAM A/B piecewise-region controls.

- `DCHVM_*`: host VM / RIOMMU-facing display control.
  - Includes host VM init request, clock gating controls, memory power request/status, RIOMMU prefetch request/status, and active/done status bits.

- `DP_STREAM_ENC0_*` and `DP_STREAM_ENC1_*`: HPO DisplayPort stream encoder controls.
  - Clock enable/source-on indicators, pixel/audio stream mux selectors, APG clock enable, FIFO enable/reset/status, FIFO levels, calibration status, and spare register definitions.
  - The chunk ends while entering the `APG6` block for stream encoder 1, so that block is incomplete.

- `APG5_*` / `APG6_*`: audio packet generator controls.
  - Visible `APG5` fields cover debug audio generator enable/reset, channel enable/disable masks, and APG memory power state controls.
  - `APG6` begins but is truncated.

- `DME5_*`: metadata engine controls.
  - Fields include HUBP requestor ID, metadata engine enable, stream type, double-buffer pending/taken/clear/disable, missed transmission status/clear, and DME memory power state.

- `VPG5_*`: video packet generator controls.
  - Generic packet byte access, frame/immediate update controls for generic packets 0 through 14, pending status bits, lock/conflict status, memory power, and ISRC packet data access.

- `DP_SYM32_ENC0_*`: DisplayPort 32-symbol encoder.
  - Core enable/reset/status, video FIFO, MSA double buffering and MSA payload registers, pixel format, hblank minimum width.
  - Generic secondary data packet controls `SDP_GSP_CONTROL0` through `14`, each with continuous/idle transmission, one-shot trigger, double-buffering, payload size, SOF reference, pending/deadline status, and transmission line number.
  - Audio SDP controls for ASP/ATP/AIP/ACM/ISRC enable, priority, ATP version, mute/status, and ASP concatenation sample-count limits.
  - Metadata packet control, MSA transmission control, VBID compressed-stream timing, video stream enable/status, panel replay, CRC control/results/status, symbol counters, ALPM sleep/wake/request/ready/hardware/status/start/interrupt controls, memory power, and spare register.

- `DP_LINK_ENC0_*`: DisplayPort link encoder clock/spare fields.

- `DP_DPHY_SYM320_*`: DisplayPort DPHY 32-symbol lane/link layer controls.
  - Enable/reset, precoder, mode, lane count, output mode, sleep start.
  - Status for current mode, encryption, VC rate/SAT update pending, scheduler status, CM mode.
  - VC rate controls 0 through 3, SAT VC config/status 0 through 3, eDP config and ASSR seeds, ALPM sleep/wake timing, test-pattern config/seeds/custom patterns, error status bits, and symbol/cycle counters.

Dependencies and integration role: this header depends only on the C preprocessor and fixed-width register semantics implied by the AMDGPU/DCN register access layer. It is meant to be included by AMD display driver code that writes MMIO registers through helper macros/functions. The masks are ABI-like hardware interface constants: changing them changes how software programs the GPU display block.

Risks:

- Values must exactly match hardware register specs. A single wrong shift or mask can corrupt unrelated fields in the same register.
- Many fields are status/ack/clear bits; misuse can accidentally clear interrupts or miss hardware events.
- Repeated register families differ mainly by numeric instance suffixes (`20/21`, `ENC0/ENC1`, `APG5/6`), making copy/paste or generator errors hard to spot manually.
- Several masks cover signed-looking or packed fields, but the header only gives masks/shifts; interpretation, sign extension, and valid enum values must come from other code or hardware docs.
- The chunk is partial: it starts mid-definition and ends mid-`APG6_APG_DBG_GEN_CONTROL`, so completeness cannot be assessed from this view.

Study notes: treat this as machine-readable hardware schema rather than normal handwritten code. Useful review checks are consistency of mask width against shift positions, symmetry across repeated instances, and whether companion register-address headers use matching register names. For learning, group fields by hardware block first, then by common patterns: enable/reset/status, double-buffer pending, interrupt status/ack, power gating, packet payload access, CRC/debug, and per-stream/per-lane configuration.
