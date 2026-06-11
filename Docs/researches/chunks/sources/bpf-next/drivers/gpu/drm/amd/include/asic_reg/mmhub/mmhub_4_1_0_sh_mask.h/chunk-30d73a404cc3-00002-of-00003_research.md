## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_1_0_sh_mask.h`

This chunk is a register bitfield definition header for AMDGPU MMHUB 4.1.0. It contains C preprocessor constants for hardware register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible content is data-only: no functions, structs, includes, or executable logic.

Important visible register groups:

- `DAGB1_RDCLI0` through `DAGB1_RDCLI23`: per-read-client arbitration/bandwidth controls. Each client has repeated fields for `VIRT_CHAN`, TLB credit checking, urgency thresholds, max/min bandwidth enable/value, OSD limiter enable, and max OSD.
- `DAGB1_RD_*`: read-side global controls, IO/GMI priority overrides, DAGB enable/jump/self-init identity controls, clock-gating controls, per-client max burst/lazy timer tables, virtual-channel controls, TLB credits, pending/busy bitmaps, FIFO/credit status, and performance counters.
- `DAGB1_SDP_*`: SDP read bandwidth, priority override, VC mapping, enable, credits, tag/VC credit reservations, request behavior, misc link-manager behavior, arbitration, clock gating, and latency sampling controls.
- `PCTL_*`: MMHUB power-control/deepsleep/register-engine definitions. This includes global power/deepsleep policy, DS0-DS16 bitmaps, per-slice busy/deepsleep config for slice 0 and 1, register-engine RAM index/data/execute controls, save-range/exclusion register ranges, status, perf counters, and reserved debug-style fields.
- `MMMC_VM_*` / `MMUTCL2_*`: shared MMVM/MMUTCL2 PF decode registers for MMIO aperture, DRAM/TOM, framebuffer offset, system aperture defaults, steering, virtual reset, cacheable/local memory apertures, clock gating, active VF/PF identity, harvest/fault group status.
- `MMVM_L2_*`: L2 VM control/status/protection fault definitions. Visible fields cover L2 cache enable/configuration, invalidation, cache sizing/force-miss controls, dummy page faults, invalidate control, protection fault enable/interrupt policy, fault status/address/default address, identity aperture, transaction limits, and group real-time class bitmap.

Dependencies are implicit: this header supplies numeric constants to AMDGPU register access code elsewhere. The chunk itself depends on no visible local symbols. It is ABI/hardware-contract relevant because the exact masks and shifts define how driver code programs MMHUB registers.

Risks and caveats:

- This is a partial chunk, starting mid-definition and ending mid-line at `MMVM_L2_MM_GROUP_RT_CLASSES__GROUP_28_RT_CLASS_MASK`; do not treat it as a complete header view.
- Several visible fields have shifts but no visible mask nearby, for example some `MIN_MGLS`/`CGLS_DISABLE` fields in DAGB/SDP clock controls, `DAGB1_RD_CNTL_MISC__IO_BYPASS_COMPRESSION__SHIFT`, `DAGB1_RDCLI_ASK2DF_PENDING__NUM__SHIFT`, parts of `DAGB1_SDP_ERR_STATUS`, and some `PCTL_STATUS` fields. Because this is a chunk, missing masks may be generator omissions or may appear outside the provided byte range.
- Repeated client/register patterns make copy/paste or generator errors hard to spot manually; consumers should prefer established helper macros for applying masks/shifts.
- Many constants touch power gating, clock gating, VM invalidation, and protection fault behavior. Incorrect values can cause hangs, stale translations, bad fault reporting, or power-management regressions.

Study notes: read this as generated hardware register metadata, not hand-written driver policy. The useful mental model is: `DAGB1` covers MMHUB data/arbitration/read-client plumbing, `SDP` covers the system data path interface and credits/priorities, `PCTL` covers power/deepsleep/register save machinery, and `MMVM/MMUTCL2` covers VM aperture, L2 cache, invalidation, and fault reporting.
