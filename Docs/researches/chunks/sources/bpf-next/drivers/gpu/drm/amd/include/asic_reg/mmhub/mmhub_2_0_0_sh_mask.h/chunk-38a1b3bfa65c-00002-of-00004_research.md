## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB 2.0.0 register bitfield header. It defines C preprocessor constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible slice starts mid-register and ends mid-`MM_ATC_L2_CNTL2`, so it is only a partial view of the file.

Important visible symbol groups:

- `MMEA0_DRAM_*`: DRAM arbitration and scheduling fields, including CAM depths, reorder limits, burst limits, priority aging/queuing/fixed/urgency coefficients, quantized priority thresholds, and read/write grouping.
- `MMEA0_ADDRNORM_*` and `MMEA0_ADDRDEC*`: address normalization and DRAM/GMI decode fields, including base/limit ranges, interleave configuration, DRAM holes, bank/channel/rank masks, address hash XOR controls, harvesting ranges, chip-select base/mask/config, column/row/bank selectors, and row-mapping selectors.
- `MMEA0_IO_*`: IO read/write client-to-group maps for CIDs 0-31, combine-flush timers, burst limits, priority coefficients, urgency controls, urgency masks, and quantized priority thresholds.
- `MMEA0_SDP_*`: SDP arbitration, final burst limits, read-only VC flags, error/halt behavior, DRAM/IO priority, tag/response credits, VC reserves, request control, and related misc policy bits.
- `MMEA0_PERFCOUNTER*`, `PCTL_PERFCOUNTER*`, `MMMC_VM_MX_L1_PERFCOUNTER*`: performance counter config/result fields with common `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, `CLEAR`, trigger, and saturation controls.
- `MMEA0_EDC_*`, `MMEA0_DSM_*`: error detection/correction counters, EDC mode/status, DSM single-write and error-injection controls for DRAM/GMI/IO command/data/page/tag memories.
- `MMEA0_CGTT_CLK_CTRL`: clock-gating timing and soft override/stall fields.
- `PCTL_*`: power/deep-sleep and register-engine control fields, including deep-sleep masks for DS0-DS16, power-gating ignore flags, RENG RAM index/data/execute controls, state-controller register-save ranges/exclusions, and PCTL tile idle/critical-register lock flags.
- `MMMC_VM_MX_L1_TLB*_STATUS`: L1 TLB busy and parity-error status bits for TLB0-TLB7.
- `MM_ATC_L2_CNTL`: ATC L2 translation/cache control fields; `MM_ATC_L2_CNTL2` begins but is truncated in the prompt.

Dependencies are implicit: this header provides bit positions and masks only. It does not define register addresses, accessors, types, or helper macros in the visible chunk. Consumers must combine these masks/shifts with register address definitions and MMIO read/modify/write helpers elsewhere.

Integration role: this file is ABI/binary-tooling-relevant because these constants encode hardware register layout. Driver code can use them to construct exact 32-bit MMIO values for MMHUB arbitration, address decoding, power control, TLB status, performance counters, and error-injection paths.

Risks and cautions:

- The chunk is partial; the opening define is missing its register/comment context, and `MM_ATC_L2_CNTL2` is cut off.
- Mask/shift values are hardware-contract constants. A one-bit typo can silently program the wrong hardware field.
- Many fields repeat across read/write, DRAM/IO/GMI, PCTL0/1/2, and ADDRDEC0/1. Copy-paste or generator mistakes would be hard to spot without comparing against the hardware spec.
- High-bit masks such as `0x80000000L` should be handled with unsigned-aware register code to avoid sign-extension surprises in downstream expressions.

Study notes: read this as a register schema, not executable logic. The most useful navigation strategy is by prefix: `MMEA0_*` for memory-engine arbitration/addressing/error controls, `PCTL*` for power/control state machinery, `MMMC_VM_MX_L1_*` for L1 TLB status/perf, and `MM_ATC_L2_*` for translation-cache controls.
