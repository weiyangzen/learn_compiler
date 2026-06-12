# Chunk Research: chunk_85bd9629f447_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 23615-25982

## Scope

This chunk is a generated-style C preprocessor slice from the AMD MMHUB 9.4.1 shift/mask register header. It contains register field metadata only: comment headings and `#define` constants. There are no functions, structs, enums, includes, runtime branches, memory accesses, or include-guard boundaries visible in this range.

The range defines 2,161 macros: 1,079 `__SHIFT` constants and 1,082 `_MASK` constants. The usual exported API pattern is `REGISTER__FIELD__SHIFT` for a field's low bit and `REGISTER__FIELD_MASK` for the corresponding bit mask. The count is imbalanced because the chunk starts inside `PCTL0_MMHUB_DEEPSLEEP_IB` and ends inside `VML2VC0_VM_INVALIDATE_ENG7_REQ`.

## APIs And Data Defined

The first block continues `PCTL0` power/state-control definitions:

- The tail of `PCTL0_MMHUB_DEEPSLEEP_IB`, including `DS10` through `DS16`, `SETCLEAR`, and all visible masks for `DS0` through `DS16`.
- `PCTL0_MMHUB_DEEPSLEEP_OVERRIDE` and `_IB` fields for deep-sleep override bits across `DS0` through `DS16`, with non-IB override also exposing `DS_ATHUB`.
- `PCTL0_PG_IGNORE_DEEPSLEEP` and `_IB` fields for power-gating ignore behavior across `DS0` through `DS16`, `DS_ATHUB` where present, and `ALLIPS`.
- Per-slice `PCTL0_SLICE0` through `PCTL0_SLICE4` `CFG_DAGB_BUSY`, `CFG_DS_ALLOW`, and `CFG_DS_ALLOW_IB` fields. The busy registers expose a full-width `DB_LNCFG` field, while allow registers expose dense per-DS bitfields.
- `PCTL0_UTCL2_MISC` and `PCTL0_SLICE0` through `PCTL0_SLICE4_MISC` fields for critical register locking, tile idle thresholds, register-engine memory light sleep, PGFSM command-done forcing, register-engine-on-update behavior, read timer enable, and per-slice `DEEPSLEEP_DISCSDP`.
- `PCTL0_UTCL2_RENG_EXECUTE` and `PCTL0_SLICE0` through `PCTL0_SLICE4_RENG_EXECUTE` register-engine control fields, including execute-now, mode, start pointer, and end pointer. UTCL2 has wider pointer masks than the slices.
- `PCTL0_*_RENG_RAM_INDEX` and `PCTL0_*_RENG_RAM_DATA` for UTCL2 and slices 0-4. UTCL2 index is 11 bits; per-slice index is 10 bits; data is full 32 bits.
- `PCTL0_*_STCTRL_REGISTER_SAVE_RANGE0` through `RANGE4` and `EXCL_SET0/1` for UTCL2 and slices 0-4. Ranges use 16-bit base and limit halves; exclusion sets use two 16-bit exclusion fields.

The next address blocks cover MMHUB L1 TLB status and performance counters:

- `mmhub_l1tlb_vml1dec`: `VML1_0_MC_VM_MX_L1_TLB0_STATUS` through `TLB7_STATUS`, each exposing a 16-bit `BUSY` field.
- `mmhub_l1tlb_vml1pldec`: `VML1PL0_MC_VM_MX_L1_PERFCOUNTER0_CFG` through `PERFCOUNTER3_CFG`, each defining `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR`; `VML1PL0_MC_VM_MX_L1_PERFCOUNTER_RSLT_CNTL` selects counters and start/stop triggers, with `ENABLE_ANY`, `CLEAR_ALL`, and `STOP_ALL_ON_SATURATE`.
- `mmhub_l1tlb_vml1prdec`: `VML1PR0_MC_VM_MX_L1_PERFCOUNTER_LO` and `_HI`, exposing the low 32 bits, high 16 bits, and a high-half compare value.

The `mmhub_utcl2_atcl2dec` block defines ATC L2 translation/cache control state:

- `ATCL2_0_ATC_L2_CNTL`, `CNTL2`, `CNTL3`, and `CNTL4` fields for translation request limits, cache invalidate mode, default-page routing, bank selection, cache update mode, VMID mode, big-page fragment sizing, ATS credits, invalidation delay, and multimedia IFIFO transaction limits.
- `ATCL2_0_ATC_L2_CACHE_DATA0/1/2` fields for cache entry valid state, cached attributes, virtual page address pieces, and physical page address.
- `ATCL2_0_ATC_L2_STATUS`, `STATUS2`, and `STATUS3` fields for busy state and parity error information.
- Clock and memory power controls in `ATCL2_0_ATC_L2_MISC_CG`, `MEM_POWER_LS`, and `CGTT_CLK_CTRL`.
- 4K and 2M DSM index/control fields for error injection, single writes, SEC/DED counts, and force-uncorrectable testing.
- `ATCL2_0_ATC_L2_MM_GROUP_RT_CLASSES`, a full-width group real-time class map.

The `mmhub_utcl2_vml2pfdec` block defines L2 page-fault, cache, identity, and parity metadata:

- `VML2PF0_VM_L2_CNTL`, `CNTL2`, `CNTL3`, and `CNTL4` for enabling L2 cache/fragment processing, endian swap modes, PDE/PTE cache modes, invalidate controls, bank selection, effective sizes, force-miss controls, partition count, physical TAP request controls, multimedia IFIFO limits, and clock-gating override.
- `VML2PF0_VM_L2_STATUS` busy and parity-error indicators.
- Dummy page fault control and dummy page address registers.
- Protection fault controls `VML2PF0_VM_L2_PROTECTION_FAULT_CNTL`, `CNTL2`, `MM_CNTL3`, and `MM_CNTL4`, including status clearing, default fault-enable behavior, retry/no-retry interrupt routing, active page migration, and VML1 read/write client no-retry masks.
- Protection fault status and address registers exposing more-faults, walker error, permissions, mapping error, client ID, read/write, atomic, VMID, VF/VFID, logical fault address, and default physical fault address fields.
- Context1 identity aperture low/high logical addresses and shared identity physical offset fields.
- `VML2PF0_VM_L2_MM_GROUP_RT_CLASSES`, a dense 32-bit per-group real-time class map.
- Reserved client-ID bank selection controls, parity checking/forced mismatch controls, and L2 clock-gating timing/override fields.

The final visible block starts `mmhub_utcl2_vml2vcdec` virtual context and invalidation definitions:

- `VML2VC0_VM_CONTEXT0_CNTL` through `VML2VC0_VM_CONTEXT15_CNTL`. Each context uses the same layout: context enable, page-table depth, page-table block size, retry controls, and interrupt/default enables for range, dummy page, PDE0, valid, read, write, and execute protection faults.
- `VML2VC0_VM_CONTEXTS_DISABLE`, with one disable bit per context 0-15.
- `VML2VC0_VM_INVALIDATE_ENG0_SEM` through `ENG17_SEM`, each exposing a one-bit semaphore.
- `VML2VC0_VM_INVALIDATE_ENG0_REQ` through the beginning of `ENG7_REQ`. Each complete visible invalidate request exposes per-VMID invalidate bits, flush type, L2 PTE/PDE0/PDE1/PDE2 invalidate selectors, L1 PTE invalidate, and protection-fault-status-address clear. `ENG7_REQ` is only partially visible.

These macros are the API surface. Users can reference them directly or through token-pasting register helpers, so exact register names, field names, numeric shifts, and masks are all externally significant.

## Control Flow

There is no runtime control flow in this chunk. It does not call functions, branch, loop, or mutate C state.

The indirect control flow is in consumers:

1. MMHUB 9.4 code includes `mmhub_9_4_1_offset.h`, `mmhub_9_4_1_default.h`, and `mmhub_9_4_1_sh_mask.h`.
2. AMDGPU helper macros such as `REG_SET_FIELD`, `RREG32_SOC15_OFFSET`, and `WREG32_SOC15_OFFSET` combine register offsets/defaults with these shift/mask definitions.
3. Driver code programs or decodes MMIO register values for L2 cache setup, VM context setup, TLB/cache invalidation, fault handling, clock gating, and power-management behavior.

The visible hardware behavior is implemented outside this header, primarily in MMHUB driver code and in the GPU hardware blocks described by the field names.

## State And Data Effects

The chunk has no mutable software state. Its state effect is contractual: it defines how 32-bit MMHUB register values are packed for this ASIC generation.

The represented hardware state includes:

- PCTL0 deep-sleep allow, override, ignore, slice busy, register-engine, and state-save controls.
- L1 TLB busy status and performance counter configuration/result selection.
- ATCL2 translation request limits, cache content readout fields, cache invalidation behavior, parity status, DSM error injection controls, and clock/memory power settings.
- VML2PF L2 cache configuration, invalidate controls, page fault policy, identity aperture mapping, protected fault status/address capture, reserved-client bank routing, parity checking, and clock-gating overrides.
- VML2VC virtual memory context enable/fault policy bits, context disable state, invalidation semaphores, and invalidate request command fields.

Incorrect constants would not corrupt local C memory by themselves, but downstream code could program or interpret the wrong hardware bits. In this chunk that can affect GPU virtual memory setup, TLB/cache invalidation, page fault handling, interrupt routing, parity/error injection behavior, clock gating, or deep-sleep entry permissions.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c` includes this header and uses visible `VML2PF0_VM_L2_*` and `VML2VC0_VM_CONTEXT0_CNTL` fields through `REG_SET_FIELD` and SOC15 MMIO helpers.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h` supplies matching `mm...` register offset and base-index macros. This chunk only supplies bit layouts.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h` supplies matching reset/default values for many registers in this range, including PCTL0, ATCL2, VML2PF, and VML2VC registers.
- SOC15/AMDGPU register helper macros are required for normal consumers that token-paste `REGISTER` and `FIELD` into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
- Sibling MMHUB generated headers for nearby generations contain similar register families, but generation-specific differences are meaningful. For example, comparable PCTL0 deep-sleep fields exist in MMHUB 1.7 and 1.8.0 headers, but this report covers only the MMHUB 9.4.1 field map.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask error can silently alter unrelated hardware fields.
- Macro spelling is an ABI-like source contract for token-pasting helpers. Renaming a field can break consumers even if the numeric value is unchanged.
- Offsets/defaults must be paired with the same ASIC generation. These field macros do not define absolute register addresses and should not be mixed with another generation's offset header.
- Repeated families must remain internally aligned. PCTL0 slice 0-4, VML2VC context 0-15, and invalidation engine 0-17 layouts intentionally repeat; a drift in one instance can compile while changing one slice, context, or engine only.
- Dense bitmaps are fragile. `DS0`-`DS16`, context disable bits, group RT class bits, and per-VMID invalidate bits depend on exact bit positions.
- Fault and invalidate controls are high-impact fields. Wrong masks for retry/no-retry fault policy, fault status clearing, L1/L2 invalidate selection, or flush type can cause stale translations, missing interrupts, or misleading fault diagnostics.
- Several fields use full-width masks such as `0xFFFFFFFFL`; consumers must avoid applying additional shifts or signed interpretations that narrow these hardware values.
- The file appears generated from register data. Manual edits should be treated as high risk unless checked against the authoritative register database or hardware documentation.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the start of `PCTL0_MMHUB_DEEPSLEEP_IB`, including the register heading and `DS0` through `DS9` shift constants. This chunk starts at `DS10__SHIFT` but includes all `PCTL0_MMHUB_DEEPSLEEP_IB` masks.
- The surrounding PCTL0 address block begins before this range. Earlier PCTL0 control, status, and deep-sleep definitions are required for a complete PCTL0 summary.
- The chunk introduces address block comments for `mmhub_l1tlb_vml1dec`, `mmhub_l1tlb_vml1pldec`, `mmhub_l1tlb_vml1prdec`, `mmhub_utcl2_atcl2dec`, `mmhub_utcl2_vml2pfdec`, and `mmhub_utcl2_vml2vcdec`, but later registers in `mmhub_utcl2_vml2vcdec` continue beyond this range.
- Lines after this chunk complete `VML2VC0_VM_INVALIDATE_ENG7_REQ` masks and continue with invalidate request definitions for engines 8 and higher. Only the first `ENG7_REQ` mask is visible here.
- The matching register addresses, reset defaults, hardware programming sequences, and interrupt/fault handling code are outside this chunk.
