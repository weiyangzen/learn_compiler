## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_sh_mask.h`

This chunk is a generated-style AMD GPU MMHUB 3.3.0 register bitfield header. It defines `__SHIFT` and `__MASK` macros for hardware registers, with no functions, structs, includes, or executable logic visible. The chunk begins mid-definition and ends mid-`MMVM_CONTEXT7_CNTL`, so it is only a partial view of the file.

Important register groups visible:

- `DAGB0_*`: performance counters, L1 TLB register read/write controls, SDP bandwidth, priority, VC mapping, credits, error status, request controls, arbitration, clock gating, and latency sampling.
- `PCTL_*`: MMHUB power/control state, deep sleep overrides, slice-level deep sleep allow masks, RENG RAM/index/data controls, register-save ranges/exclusions, status, and PCTL performance counters.
- `MMMC_VM_MX_L1_*`: L1 TLB status and performance counter controls/results, plus TLS0 protection fault status/address fields.
- `MMVM_L2_SAW_*`: L2 cache/control, invalidation, context 0 page table configuration, context disable masks, and busy pipe status.
- `MM_ATC_L2_*`: address translation cache L2 controls, cache data registers, fragment sizing, status/parity, clock gating, memory power, and SDP port clock enable fields.
- `MMVM_L2_*`: main VM L2 cache controls, protection fault controls/status/addresses, identity aperture/offset fields, bank selection, parity injection/checking, clock gating, credit safety, cache dump controls, and context control registers.
- `MMVM_CONTEXT0_CNTL` through visible `MMVM_CONTEXT7_CNTL`: repeated per-context VM enable, page table depth/block size, retry behavior, and protection fault interrupt/default controls.

Dependencies are entirely macro-level in this chunk. The definitions are meant to be consumed by driver code that reads/modifies MMIO registers using these masks and shifts. The file’s integration role is ABI-like: these constants encode the hardware contract between the AMD DRM driver and MMHUB silicon/register spec.

Risks and cautions:

- Values must match the hardware spec exactly; a single wrong shift or mask can corrupt unrelated register fields.
- Several fields are write/control sensitive: invalidation bits, clear-fault bits, crash-on-fault bits, power-gating/deep-sleep bits, and clock-gating overrides.
- Repeated context and slice macros invite copy/paste drift; context/slice index differences should be checked carefully.
- High-bit masks such as `0x80000000L` are common; call sites should use compatible unsigned-width handling when combining or shifting values.
- Reserved fields and full-width masks should not be treated as permission to write arbitrary values.

Study notes: read this as a register map, not behavior. Pair each `REGISTER__FIELD__SHIFT` with its matching `REGISTER__FIELD_MASK`; call sites typically compute field values by shifting and masking. The main conceptual areas are MMHUB request arbitration/SDP flow control, power management via PCTL, VM L1/L2 translation cache control, protection fault capture, and per-VM-context page table configuration.
