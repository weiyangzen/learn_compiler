## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB register bitfield header. It defines `*_SHIFT` and `*_MASK` constants for MMHUB 1.8.0 DAGB register fields, covering the tail of `DAGB1` and the beginning of `DAGB2`. These macros are intended for register packing/unpacking in low-level driver code, not for standalone logic.

Important symbol groups visible:

- `DAGB1_RD_VC[4-7]_CNTL`, `DAGB1_WR_VC[0-7]_CNTL`, and `DAGB2_RD_VC[0-7]_CNTL`: virtual-channel credit and bandwidth controls. Common fields include `STOR_CREDIT`, `EA_CREDIT`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- `DAGB1_RDCLI*`, `DAGB1_WRCLI*`, `DAGB2_RDCLI*`, `DAGB2_WRCLI*`: per-client read/write control fields for 16 clients, with virtual-channel selection, TLB credit checking, urgency thresholds, bandwidth limits, and OSD limits.
- `*_CNTL`, `*_GMI_CNTL`, `*_CNTL_MISC`, `*_CNTL_MISC2`: global DAGB read/write control and miscellaneous configuration, including clock/window settings, IO level override, VC sharing, credit pool sizing, remap fields, clock-gating disables, and urgency behavior.
- `*_ADDR_DAGB*`, `*_DATA_DAGB*`, `*_OUTPUT_DAGB*`: DAGB arbitration/burst/lazy-timer configuration for address, data, and output paths, generally packed as 4-bit fields for VC or client slots.
- `*_CGTT_CLK_CTRL`, `*_L1TLB_*_CGTT_CLK_CTRL`, `*_ATCVM_*_CGTT_CLK_CTRL`: clock-gating timing and override controls with `ON_DELAY`, `OFF_HYSTERESIS`, `LS_ASSERT_HYSTERESIS`, `LS_OVERRIDE`, and `SOFT_OVERRIDE`.
- Error/status/perf groups for `DAGB1`: `DAGB1_FATAL_ERROR_*`, `DAGB1_FIFO_EMPTY`, `DAGB1_FIFO_FULL`, `DAGB1_WR_CREDITS_FULL`, `DAGB1_RD_CREDITS_FULL`, `DAGB1_PERFCOUNTER*`, and `DAGB1_L1TLB_REG_RW`.

Dependencies are implicit: this header provides constants consumed by AMDGPU MMHUB initialization, diagnostics, perf counter, and register access code elsewhere. It depends on matching register address definitions from neighboring AMD ASIC register headers; this chunk only supplies bit positions and masks, not register offsets or helper functions.

Integration role: code using these macros will typically combine a value with `FIELD << *_SHIFT` and `*_MASK`, often via AMDGPU register-field helper macros. Correctness depends on these constants matching the hardware register spec exactly. The repeated `DAGB1`/`DAGB2` and read/write symmetry suggests this file is machine-generated from ASIC register descriptions.

Risks and maintenance notes:

- Manual edits are high risk: a one-bit shift or mask error can silently misprogram MMHUB arbitration, credit accounting, clock gating, or fatal-error decoding.
- Many register layouts are repeated across clients/VCs/DAGB instances; duplication makes visual review difficult and favors generator-based validation.
- Several masks cover high bits, e.g. `0x80000000L`, `0xFC000000L`, `0xFFFFFFFFL`; callers should use unsigned-width-safe register types to avoid signedness surprises.
- The chunk starts and ends mid-file, so include guards, includes, earlier `DAGB1` definitions, complete `DAGB2` coverage, and any trailing metadata are not visible here.

Study notes: read the macro name from left to right as `BLOCK_REGISTER__FIELD_{SHIFT|MASK}`. For example, `DAGB1_FATAL_ERROR_STATUS3__OP_MASK` extracts the `OP` field from `DAGB1_FATAL_ERROR_STATUS3`, while `DAGB2_WRCLI10__MAX_BW_MASK` targets the max-bandwidth field for DAGB2 write client 10. The repeated layouts make it useful to compare corresponding `RD`/`WR` and `DAGB1`/`DAGB2` groups when studying MMHUB arbitration behavior.
