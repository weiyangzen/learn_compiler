## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`

This chunk is a generated bitfield-definition header for AMD MMHUB 9.4.1 registers. It contains only `#define` constants, pairing `__SHIFT` and `__MASK` macros so driver code can pack/unpack MMIO register fields without hardcoding bit positions. The chunk begins and ends mid-stream, so it is a partial view rather than a self-contained unit.

Important visible symbol groups:
- `PCTL0_*`: power/deepsleep and slice control fields. `PCTL0_MMHUB_DEEPSLEEP_*`, `PCTL0_PG_IGNORE_DEEPSLEEP*`, and `PCTL0_SLICE{0..4}_CFG_DS_ALLOW*` expose per-domain `DS0..DS16` enable/override bits, with `*_IB` variants for a second path/interface. `PCTL0_*_MISC`, `*_RENG_EXECUTE`, `*_RENG_RAM_*`, and `*_STCTRL_REGISTER_SAVE_*` configure register-engine execution, RAM indexing/data, and save/restore ranges/exclusions for UTCL2 and slices 0..4.
- `VML1_*`: L1 TLB status and perf counter programming. `VML1_0_MC_VM_MX_L1_TLB{0..7}_STATUS` gives busy/parity status, while `VML1PL0_*PERFCOUNTER*_CFG`, `*_RSLT_CNTL`, and `VML1PR0_*` define counter select/mode/start-stop control and low/high result registers.
- `ATCL2_0_*`: ATC L2 control/status/cache debug fields. These macros cover translation request limits, invalidate mode, bank selection, cache entry data layout, parity/error status, clock-gating, memory power LS, DSM/error injection, and MM RT class grouping.
- `VML2PF0_*`: VM L2 page-table walker / cache / protection-fault control. Visible fields configure L2 enablement, fragment handling, invalidate behavior, bank/cache sizing, parity controls, dummy-page fault handling, protection-fault reporting, identity aperture, reserved CID behavior, and RT grouping.
- `VML2VC0_*`: per-VM-context control and invalidation engine control. `VM_CONTEXT{0..15}_CNTL` repeats the same fault-policy layout per context, `VM_CONTEXTS_DISABLE` provides a global mask, and `VM_INVALIDATE_ENG{0..17}_SEM/REQ` define semaphore and invalidate request fields for multiple engines.

Dependencies and integration role:
- This header has no code or includes in the visible chunk; it is pure data for compile-time register definitions.
- It is intended to be consumed by low-level AMDGPU/MMHUB code together with register-offset headers and bitfield helper macros/functions elsewhere in the driver stack. On its own, it does not perform access; it defines the ABI-relevant field layout that MMIO programming code must honor exactly.

Risks:
- The file is highly repetitive and clearly generated; manual edits would be error-prone, especially where the same layout is cloned across slices, contexts, and invalidate engines.
- Semantically close macros differ subtly across blocks, for example `RENG_EXECUTE` start/end pointer mask widths differ between `UTCL2` and `SLICE*`, and `*_IB` variants are easy to confuse with their non-IB counterparts.
- Many controls are safety-critical for VM translation and power management: protection-fault bits, invalidate controls, parity injection, and deepsleep overrides can cause hard-to-debug failures if the wrong mask or shift is used.
- Because the chunk is partial, the first line appears truncated and the final `VML2VC0_VM_INVALIDATE_ENG7_REQ` block is cut off; any study or tooling built from this excerpt alone would be incomplete.

Study notes:
- Read this header as a register schema, not logic. The useful pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`.
- The chunk is organized by hardware address blocks: `mmhub_l1tlb_vml1dec`, `mmhub_utcl2_atcl2dec`, `mmhub_utcl2_vml2pfdec`, `mmhub_utcl2_vml2vcdec`. Those boundaries are the best way to map symbols back to hardware subsystems.
- Repetition is meaningful: slice-local registers (`SLICE0..4`), VM contexts (`CONTEXT0..15`), and invalidate engines (`ENG0..17`) indicate replicated hardware instances with identical programming models.
