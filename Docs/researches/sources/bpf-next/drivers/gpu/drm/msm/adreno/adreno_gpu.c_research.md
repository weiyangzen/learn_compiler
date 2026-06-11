# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/adreno_gpu.c

Source group: `group-001712-2ebb784eee8a`
Grouped report: `Docs/researches/groups/group-001712-2ebb784eee8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/adreno_gpu.c`
Purpose: common Adreno DRM/MSM runtime implementation for firmware loading, VM/MMU setup, fault handling, ringbuffer control, GPU state capture, power level discovery, and core init/cleanup.

Important symbols/configuration:
- Module param `address_space_size` overrides private GPU VA size globally.
- `zap_available` caches whether secure “zap shader” loading is supported.
- Firmware path selection is centralized in `adreno_request_fw()` with `FW_LOCATION_*` state, preferring `qcom/` direct loads, then legacy paths, then helper-backed loads.
- `adreno_private_vm_size()` derives VA from TTBR1 IAS unless overridden or forced by `ADRENO_QUIRK_4GB_VA`.
- Fault flow is split between `adreno_fault_handler()`, `adreno_check_and_reenable_stall()`, and crashstate capture helpers.
- Debug/coredump helpers serialize ring/register state and optionally ASCII85-encode payloads.

Dependencies/integration:
- Ties together Qualcomm SCM/PAS auth, MDT firmware loader, OCMEM, OPP, nvmem speedbin, IOMMU/MMU plumbing, GEM VM creation, runtime PM, and MSM DRM-private fault controls.
- Exposes the common entrypoints consumed by generation-specific code through `struct adreno_gpu_funcs` and `msm_gpu_init()`.

Risks:
- `zap_available` is process-global, so one probe-time failure can suppress zap loading for later devices in the same kernel.
- `adreno_fw_create_bo()` strips the first 4 firmware bytes by convention; callers must know that format.
- `adreno_fault_handler()` intentionally disables stall-on-fault for 500 ms after a fault storm, which can reduce diagnostic fidelity for subsequent faults.
- `adreno_request_fw()` mutates `fwloc` based on first success/failure; mixed firmware layouts across boots or devices are a subtle test axis.

Study notes:
- Read this together with `adreno_gpu.h`, `msm_gpu.*`, and generation-specific GPU files to see how the common layer hands off timestamping, MMU fault decoding, and power sequencing.
- The secure firmware path (`adreno_zap_shader_load()` / `zap_shader_load_mdt()`) is a key boot dependency for newer secure-mode parts.
