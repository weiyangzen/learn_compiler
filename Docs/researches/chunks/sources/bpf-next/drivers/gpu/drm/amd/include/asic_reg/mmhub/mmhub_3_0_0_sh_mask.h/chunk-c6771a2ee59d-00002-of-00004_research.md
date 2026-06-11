## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for MMHUB 3.0.0. It defines `__SHIFT` and `_MASK` constants used by driver code to pack, unpack, and test fields in 32-bit MMHUB hardware registers. The visible chunk starts mid-file, with a truncated leading token (`ASK 0x0000001FL`), so the surrounding register context is not available here.

Important symbol groups:

- `DAGB1_*`: read client, virtual channel, bandwidth, credit, latency, FIFO, performance counter, SDP, and clock-gating controls for DAGB instance 1.
- `DAGB1_RDCLI0` through `DAGB1_RDCLI23`: repeated per-client read-control fields for `VIRT_CHAN`, TLB credit checking, urgency levels, max/min bandwidth, OSD limiter, and max OSD.
- `DAGB1_RD_VC0_CNTL` through `DAGB1_RD_VC5_CNTL`, plus IO/GMI VC controls: per-virtual-channel storage credits, bandwidth throttles, minimum bandwidth, and outstanding-data limits.
- `DAGB1_SDP_*`: SDP enablement, request policy, priorities, VC mapping, tag/credit reserves, error status, arbitration, latency sampling, and clock gating.
- `PCTL_*`: MMHUB power/control block fields for page gating, deep sleep overrides, slice-level deep sleep allowances, RENG RAM execution/index/data access, register-save ranges, status, and perf counters.
- `MMMC_VM_MX_L1_*`: L1 TLB status and performance counter controls.
- `MM_ATC_L2_*`: ATC L2 cache/control/status fields, cache data registers, clock/power controls, SDP port controls, and FFBM access/invalidation fields.
- `MMVM_L2_*`: visible beginning of VM L2 control fields for cache enablement, endian swap modes, fragment processing, invalidation, VMID/cache modes, and queue/cache sizing.

Dependencies are implicit: this header is meant to be included by AMDGPU/MMHUB implementation code alongside address-definition headers. These macros do not perform I/O themselves; they provide constants consumed by register access helpers, bitfield composition macros, or direct read/modify/write logic elsewhere.

Integration role: this file is ABI/binary-tooling-relevant because every mask and shift encodes a hardware register layout. Driver initialization, power management, VM/TLB invalidation, performance counter setup, fault handling, and clock-gating paths can rely on these constants to program MMHUB registers correctly.

Risks:

- Any incorrect mask/shift silently writes the wrong hardware bits, which can cause hangs, bad memory translations, broken power states, incorrect performance data, or missed errors.
- Many repeated blocks differ only by index; copy-generation consistency matters, especially for `DAGB1_RDCLI*`, slice 0/1, and perf counter registers.
- Several fields use full-width masks such as `0xFFFFFFFFL`; consumers must avoid shifting beyond field width or treating these as signed values.
- Reserved fields are exposed as masks but should generally not be modified unless hardware documentation requires it.
- This chunk is partial, so address offsets, include guards, helper macros, and adjacent register definitions are not visible.

Study notes:

- Read macros in pairs: `FIELD__SHIFT` gives bit position; `FIELD_MASK` gives the occupied bits after shifting.
- `DAGB1` appears to describe one DAGB instance’s read/SDP datapath and diagnostics.
- `PCTL` is the power/deep-sleep/register-save control plane.
- `MMMC_VM_MX_L1` covers L1 TLB status/perf.
- `MM_ATC_L2` and `MMVM_L2` cover translation/cache behavior at L2.
- Treat this as generated hardware contract data, not hand-authored logic.
