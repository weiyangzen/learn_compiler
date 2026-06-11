## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`

Partial view of a generated AMD DCN 4.2 register shift/mask header. This chunk defines C preprocessor constants for bitfield positions (`__SHIFT`) and masks (`_MASK`) for DisplayPort pipe `DP4`, DSC encoder/compressor instances `DSC_TOP0..3`, `DSCCIF0..3`, `DSCC0..3`, and DSC-related DC perfmon blocks `DC_PERFMON17..19`.

Important visible symbol groups:
- `DP4_DP_*`: DisplayPort stream sideband and power-management fields, including secondary packet/GSP send controls, metadata transmission, double-buffer status, MSO/GSP8-11 controls, AUX-less ALPM, symbol counters, panel replay tunneling optimization, and fast-training status/control.
- `DSC_TOPn_*`: top-level DSC clock/debug/test controls for instances 0 through 3.
- `DSCCIFn_DSCCIF_CONFIG0`: DSC input pixel format, bits per component, and double-buffer update pending fields.
- `DSCCn_DSCC_*`: DSC compressor configuration, PPS programming fields, interrupt enables/status/clear bits, memory power control, error counters, fullness counters, and debug bus controls.
- `DC_PERFMON17..19_*`: performance counter control/state/value register fields tied to DSC display perfmon blocks.

Dependencies are purely macro-level: consumers must combine these masks/shifts with matching register address definitions from companion ASIC register headers. There are no functions, types, includes, or runtime logic in this chunk.

Integration role: this file is ABI/binary-tooling relevant because these constants encode hardware register layout. AMD display driver code can use them for read-modify-write MMIO operations, interrupt status handling, DSC PPS packing, debug/perf counter setup, and power/ALPM sequencing.

Risks:
- Values are hardware-contract data; changing any mask/shift without regenerating from authoritative register specs can silently corrupt MMIO programming.
- Many groups are repeated per instance with only numeric prefixes changed, so copy/paste or generation errors are hard to notice by review.
- Several status/clear/ack fields share registers; writes must preserve unrelated bits and respect write-one-to-clear semantics where applicable.
- This is a partial chunk ending mid-definition at `DSCC3_DSCC_PPS_CONFIG7__NFL_BPG_OFFSET_MASK`, so the visible file is incomplete and should not be treated as a full register map.

Study notes:
- Read names as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- DSC PPS fields mirror display stream compression packet parameters such as dimensions, slice size, BPP, RC thresholds, and QP ranges.
- `DP4` focuses on DisplayPort packet timing, ALPM, counters, and training; `DSCC*` focuses on DSC compression behavior and diagnostics; `DC_PERFMON*` exposes monitoring controls for those blocks.
