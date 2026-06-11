## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`

This chunk is a hardware register bitfield header for AMD MMHUB 1.7. It defines C preprocessor constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There is no executable logic here; the file is a source-level hardware ABI map used by driver code to compose, extract, and test MMIO register values.

Important visible register groups include:

- `MMEA5_*`: DSM/ECC/error injection, clock gating, EDC mode, error status, address decode, request blocking, and miscellaneous always-on controls.
- `MC_VM_MX_L1_TLB*_STATUS`: L1 TLB busy/parity status bits for TLB instances 0-7.
- `MC_VM_MX_L1_PERFCOUNTER*`: L1 performance counter configuration and result control.
- `PCTL0_*`: MMHUB power-control/deep-sleep controls, overrides, ignore masks, per-slice deep-sleep allowance, slice busy config, and miscellaneous lock/timer controls.
- `ATC_L2_*`: ATC L2 translation/cache control, cache data registers, status, clock gating, memory power, DSM error injection, transaction limits, and real-time class grouping.
- `L2TLB_*` and `UTC_GPUVA_VMID_TRANSLATION_ASSIST_*`: L2 TLB status and explicit translation-assist request/response fields including address, VMID/VFID, permissions, client ID, ACK/NACK, and attributes.
- `VM_L2_*`: VM L2 cache control, invalidate controls, status, dummy page fault controls, protection fault control/status/address/default-address fields, identity aperture mapping, cache parity, clock gating, ECC controls/status, and EDC configuration.
- `VM_CONTEXT0_CNTL` through partial `VM_CONTEXT10_CNTL`: repeated per-context VM control fields for enabling contexts, page-table depth/block size, retry behavior, and interrupt/default handling for range, dummy-page, PDE0, valid, read, write, and execute protection faults.

Dependencies are implicit: visible code depends only on the C preprocessor and consumers knowing the corresponding MMIO register addresses. This chunk provides masks/shifts but not register offsets, access helpers, or semantic enums. It is likely included by AMDGPU register programming code that writes fields via mask/shift helpers.

Integration role is hardware-contract critical. These constants encode bit positions in MMHUB registers, so they form part of the driver’s binary-facing interface to the GPU. Fault handling, cache invalidation, virtual memory setup, power management, performance counters, and ECC/error-injection paths all depend on these values being exact.

Risks are mainly correctness and side effects. A wrong mask or shift can silently program the wrong hardware bit. Some fields are especially sensitive: `CRASH_ON_*`, fault interrupt enables, cache invalidation, parity/ECC injection, deep-sleep overrides, critical register locks, and request blocking. The chunk starts and ends mid-file, so surrounding include guards, register offset definitions, and the completion of `VM_CONTEXT10_CNTL` are not visible.

Study notes: read these definitions as register schema, not behavior. For each field, apply `(value << SHIFT) & MASK` when constructing writes, and use `(reg & MASK) >> SHIFT` when decoding. Repeated slice/context/perfcounter blocks usually share layouts, but the exact visible constants should still be treated as authoritative per register.
