## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 11.5.0. It defines C preprocessor constants for register field shifts and masks, mostly in `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` pairs. The visible portion is data-only: no functions, structs, includes, or executable logic.

Important symbol groups include clock-gating controls such as `CGTT_CP_CLK_CTRL`, `CGTT_CPF_CLK_CTRL`, `CGTT_CPC_CLK_CTRL`, `GFX_ICG_*`, `ICG_*`, and `RLC_CLK_CNTL`. These expose fields for `OFF_HYSTERESIS`, `ON_DELAY`, `MGLS_OVERRIDE`, `SOFT_STALL_OVERRIDE*`, and many per-block override bits. The masks are 32-bit register masks with `L` suffixes, often mapping one bit per field, with wider fields such as `OFF_HYSTERESIS_MASK 0x00000FF0L`.

The chunk transitions through several address blocks: `gc_hypdec`, `gc_pspdec`, `gc_gfx_imu_gfx_imudec`, `gc_gfx_imu_gfx_imu_pspdec`, and `gccacind`. These sections define virtualization/hypervisor-facing controls, PSP/debug remapping registers, GFX IMU mailbox/control/status registers, and CAC accumulator/performance-related registers. Notable register families include `GRBM_*_REMAP_CNTL`, `RLC_*`, `GFX_IMU_C2PMSG_*`, `GFX_IMU_PIC_INT_*`, `GFX_IMU_RLC_*`, `GC_CAC_ACC_*`, and stall/release lookup table registers.

Dependencies are implicit: consumers need matching register address definitions from companion ASIC register headers, plus helper macros or driver code that applies `MASK` and `SHIFT` values when reading/writing MMIO registers. This file itself has no visible include dependencies and does not define addresses, only fields.

Its integration role is ABI/binary-tooling relevant because these constants encode hardware register layouts. Driver code can use them to compose MMIO writes, decode status registers, configure clock gating, select GPU instances, manage IMU/RLC mailboxes, and interpret counters. Any mismatch between mask/shift values and silicon documentation can cause incorrect hardware programming.

Risks are typical for generated hardware headers: manual edits are dangerous, adjacent fields may be reserved or packed, and some masks intentionally cover broad ranges such as `0xFFFFFFFFL`, `0xFFFF8000L`, or reserved high bits. The chunk begins mid-definition and ends with an incomplete `FIXED_PATTERN_PERF_COUNTER_10__PERF_COUNTER_MASK`, so this is not a standalone parseable view.

Study notes: treat each comment like `//REGISTER_NAME` as the start of a field group. Validate field width by comparing mask and shift, not by name alone. Pay close attention to repeated register families where names differ only by index, such as `GFX_IMU_C2PMSG_0` through `47`, `GC_CAC_ACC_*`, and lookup-table groups.
