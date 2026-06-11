## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`

Partial generated-style AMD DCN 4.2.0 register bitfield header. This chunk contains only preprocessor macros, mostly `__SHIFT` and `_MASK` definitions for display pipeline hardware registers. It is ABI/binary-tooling relevant because these constants encode exact MMIO register field layouts used by AMDGPU display code when programming DCN hardware.

Important visible blocks:

- `MPCC_OGAM2_*` and `MPCC_OGAM3_*`: output gamma / gamut remap fields for MPCC instances 2 and 3.
  - LUT control/index/data fields: `MPCC_OGAM*_MPCC_OGAM_LUT_INDEX`, `LUT_DATA`, `LUT_CONTROL`.
  - RAM A/B per-channel curve controls: start, start slope/base, end, offset, and repeated region descriptors `REGION_0_1` through `REGION_32_33`.
  - Region descriptors consistently pack two regions per register: LUT offset at bits `0`/`16`, segment count at bits `12`/`28`, with masks like `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, `0x70000000L`.
  - Gamut remap coefficient fields use paired 16-bit values in 32-bit registers, e.g. `C11_C12_A`, `C13_C14_B`.

- `MPC_OUT[0-3]_*`: output mux, denorm, and output CSC controls.
  - `MPC_OUT*_MUX` includes mux selection, rate-control error/ack/disable, flow-control mode, and flow-control count.
  - `MPC_OUT*_DENORM_*` defines per-output clamp min/max fields and denorm mode.
  - `MPC_OUT_CSC_COEF_FORMAT` provides one coefficient-format bit per OCSC instance.
  - `MPC_OUT*_CSC_MODE` and coefficient registers define output color-space conversion matrices for four outputs, with A/B register banks.

- `MPC_RMCM0_*` and `MPC_RMCM1_*`: repeated register layouts for RMCM instances 0 and 1.
  - Shaper controls: LUT mode/current mode, RGB offsets/scales, LUT index/data, LUT write-enable mask.
  - Shaper RAM A/B region controls, again using repeated region-pair macros through `REGION_32_33`.
  - 3D LUT controls: mode/size/current mode, index, 16-bit paired data, 30-bit data, read/write control, output normalization/offset/scale.
  - Gamut remap controls and coefficient pairs mirror the MPCC/OCSC pattern.
  - Memory power controls expose force/disable/low-power/state fields for shaper and 3D LUT memories.
  - Fast-load status exposes done, soft underflow, and hard underflow bits.

- `DC_PERFMON22_*`: beginning of display performance counter register fields.
  - `PERFCOUNTER_CNTL` includes event select, increment mode, hardware control, run-enable, restart, interrupt, active state, and selector fields.
  - `PERFCOUNTER_CNTL2` defines counted value type, hardware stop selectors, count-off selector, and selector fields.
  - `PERFCOUNTER_STATE` starts packed state/selector fields for multiple counters.

Dependencies are implicit: this header is consumed by C code or macro tables that combine register addresses from companion headers with these masks/shifts for MMIO read-modify-write operations. The chunk itself declares no functions, types, includes, or compile-time logic.

Risks and study notes:

- The file is likely generated from hardware register specs; manual edits are high risk.
- Field names are long but systematic: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The initial visible token `fine` appears to be a chunk-boundary truncation of `#define`, not valid standalone source in this partial view.
- Correctness depends on exact bit positions and masks; small changes can silently misprogram display color/gamma, LUT loading, routing, or performance counters.
- Repetition across instances (`OGAM2`/`OGAM3`, `RMCM0`/`RMCM1`, `MPC_OUT0-3`) is intentional hardware-instance duplication, not normal code duplication to refactor.
