# Chunk Research: chunk_727f9cfdaf5c_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`
Line range: 18720-21070

## Scope

This chunk is a generated AMDGPU MMHUB 1.8.0 shift/mask header slice. It defines C preprocessor constants for register fields, using the established `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention. It contains no functions, structs, enums, inline helpers, include directives, or executable statements.

The range begins in the tail of the `MMEA4_MISC2` field masks, completes visible `MMEA4` status/control fields, then covers the `aid_mmhub_pctldec0` PCTL power-control block. It continues through L1 TLB status/performance counter fields, ATC L2 and VM L2 control/fault/ECC fields, VM context control fields for contexts 0-15, VM context-disable bits, and the start of VM invalidate-engine semaphore/request fields. The range ends at the first field of `VM_INVALIDATE_ENG5_REQ`, so that register's remaining fields are outside this chunk.

## APIs And Data Defined

- Public API surface is entirely macro data: 2,184 `#define` lines across 148 visible register prefixes.
- Each register field normally has two macros: a `__SHIFT` constant giving the bit position and a `_MASK` constant giving the packed bit mask.
- The macros are intended for token-pasting and register-update helper code in AMDGPU. Consumers combine these masks/shifts with matching register-offset macros from `mmhub_1_8_0_offset.h`.
- `MMEA4_CE_ERR_STATUS_LO` and `MMEA4_CE_ERR_STATUS_HI` define correctable-error status fields: validity flags, address bits, memory ID, ECC/poison indicators, error info, and CE count.
- `MMEA4_MISC_AON` exposes always-on link-manager part-ack hysteresis and deassert mode fields.
- `PCTL0_CTRL` defines the main MMHUB power-control fields: power-gating enable, deep-sleep mode, idle thresholds, protection-fault ignore, EA0-EA5 SDP part/full acknowledge overrides, and RSMU read timer controls.
- `PCTL0_MMHUB_DEEPSLEEP_*`, `PCTL0_PG_IGNORE_DEEPSLEEP*`, and repeated `PCTL0_SLICE{0..4}_CFG_*` registers define per-domain/per-slice deep-sleep, ignore, allow, and DAGB busy controls. These use highly regular `DS0` through `DS16` bit layouts, plus `DS_ATHUB` and `DS_CANE` in override registers.
- `PCTL0_UTCL2_MISC` and `PCTL0_SLICE{0..4}_MISC` define register-engine start pointers, critical-register locks, tile idle thresholds, memory light-sleep enable, forced PGFSM completion, deep-sleep disconnect SDP, update-trigger execution, and read timer enables.
- `MC_VM_MX_L1_TLB{0..7}_STATUS` expose L1 TLB busy and parity-error status bits.
- `MC_VM_MX_L1_PERFCOUNTER{0..3}_CFG`, `MC_VM_MX_L1_PERFCOUNTER_RSLT_CNTL`, `MC_VM_MX_L1_PERFCOUNTER_LO`, and `MC_VM_MX_L1_PERFCOUNTER_HI` define L1 performance counter selection, enable/clear, trigger, counter, and compare-value fields.
- `ATC_L2_*` macros define ATC L2 translation request sizing, cache invalidation mode, host/client request options, cache data readback fields, fragment sizes, ATS credits, status bits, clock/memory power controls, DSM index/control fields for 4K/32K/2M entries, and group real-time class bits.
- `VM_L2_*` macros define VM L2 cache enablement, fragment processing, endian swap, cache split/effective sizes, invalidation controls, bank select, forced misses, busy/parity status, dummy-page fault address/control, protection-fault policy/status/default address registers, identity aperture/physical offset fields, active transaction limits, reserved client IDs, parity injection/check controls, clock-gating controls, ECC index/control/status, and UTCL2 EDC mode/configuration.
- `VM_CONTEXT{0..15}_CNTL` repeat the same field layout for all 16 VM contexts: context enable, page-table depth/block size, retry handling, and interrupt/default routing for range, dummy-page, PDE0, valid, read, write, execute, and secure protection faults.
- `VM_CONTEXTS_DISABLE` provides one disable bit for each VM context 0-15.
- `VM_INVALIDATE_ENG{0..17}_SEM` provide one semaphore bit per invalidate engine.
- `VM_INVALIDATE_ENG{0..4}_REQ` are complete in this chunk and share a common request layout: per-VMID invalidate request bits, flush type, invalidate L2 PTEs/PDE0/PDE1/PDE2, invalidate L1 PTEs, clear protection-fault status address, and log request. `VM_INVALIDATE_ENG5_REQ` starts but is incomplete in this chunk.

## Control Flow

There is no runtime control flow in the chunk itself. It is compile-time metadata.

The consuming control flow is indirect:

1. AMDGPU MMHUB code includes this header together with the matching offset header for MMHUB 1.8.0.
2. Driver code selects a register and field symbol through macros or register-table entries.
3. Register helper macros use `*_MASK` and `__SHIFT` constants to compose, extract, or update bitfields in MMIO register values.
4. The resulting MMIO reads/writes affect MMHUB power management, translation-cache behavior, VM context protection policy, fault reporting, ECC handling, and TLB invalidation.

Repeated register families are a key control-flow signal for consumers. PCTL slice registers, VM context controls, L1 TLB status registers, performance counters, and invalidate-engine request/semaphore registers all expose instance-specific macro names with identical or near-identical field layouts. Register-table builders can depend on that regularity, but this header does not implement the loops.

## State And Data Effects

- The header has no mutable software state and performs no reads or writes.
- Its constants describe hardware state bit positions for MMHUB registers.
- PCTL fields can influence hardware power-gating and deep-sleep state for MMHUB, UTCL2, slices, ATHUB, CANE, and EA SDP acknowledge paths.
- L1 TLB and ATC/VM L2 fields describe translation-cache status, invalidation, cache sizing, fragment handling, and fault-routing state.
- Fault-related fields describe both policy state and latched diagnostic state: dummy-page fault controls, VM L2 protection fault status/address/default address, context-level interrupt/default policy, client ID routing, VMID/VF/VFID, UCE/FED indicators, and clear bits.
- ECC/EDC fields describe memory error injection, counters, status flags, forced SEC-on-DED behavior, FUE/FED propagation/gating, bypass mode, and EDC disable/write-disable controls.
- VM invalidate fields describe synchronization and request state for invalidate engines, including VMID masks and cache/TLB invalidation scopes.

## Dependencies

- This file is a generated register field companion to MMHUB offset/base headers, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h`.
- Consumers depend on common AMDGPU register macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, and related MMIO read/write/update helpers that expect the `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` naming pattern.
- Runtime users are expected under the AMDGPU MMHUB/GMC/VM code paths for ASICs using MMHUB 1.8.0. This chunk alone does not identify all call sites.
- Hardware semantics are external to this file. The generated constants must match the ASIC register database used to produce the offset and shift/mask headers.
- Adjacent chunks define earlier MMEA4 fields before line 18720 and the remaining invalidate-engine request/status fields after line 21070.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A single wrong shift or mask can silently corrupt a register update even when the code still compiles.
- Shift/mask pairs must remain consistent: masks should cover the bit range implied by their corresponding shifts, and consumers rely on the exact field name stem matching between the two macros.
- Token-pasting consumers require stable names. Renaming, reordering suffixes, or changing instance numbers can break builds or redirect field updates to the wrong macro.
- Repeated layouts are easy to copy incorrectly. `VM_CONTEXT0_CNTL` through `VM_CONTEXT15_CNTL`, `VM_INVALIDATE_ENG0_REQ` through later engines, and `PCTL0_SLICE0_*` through `PCTL0_SLICE4_*` should remain structurally aligned unless the ASIC register spec intentionally diverges.
- Some fields are high-risk operational controls: protection-fault default/interrupt enables, crash-on-fault bits, active page migration/retry controls, ECC injection controls, EDC bypass/disable controls, power-gating overrides, and invalidation request bits.
- The chunk starts in the middle of the `MMEA4_MISC2` register and ends in the middle of `VM_INVALIDATE_ENG5_REQ`; standalone validation over this line range will see incomplete register families by design.
- Because this is generated preprocessor data, formatting churn can be dangerous if it obscures generated provenance or changes macro spellings without changing compiler-visible syntax.

## Unresolved Cross-Chunk References

- Lines before 18720 contain the beginning of `MMEA4_MISC2`, including its earlier shifts and masks.
- Lines after 21070 contain the rest of `VM_INVALIDATE_ENG5_REQ` and likely additional invalidate-engine request/status fields for the remaining engines.
- The matching offset header is outside this chunk, so absolute register offsets and base index selection cannot be verified here.
- The driver code that programs MMHUB 1.8.0 registers is outside this chunk; this report infers consumer behavior from the standard AMDGPU generated-register macro contract.
- The authoritative ASIC register source used to generate this header is not present in the chunk, so reserved fields, undocumented bit encodings, and hardware side effects require cross-checking against generated source data or vendor documentation.
