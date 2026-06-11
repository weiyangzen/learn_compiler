# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_virt.h

Source group: `group-001331-5709d7636169`
Grouped report: `Docs/researches/groups/group-001331-5709d7636169_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_virt.h`
- Purpose: SR-IOV virtualization types, feature flags, message-layout helpers, capability bitmap declaration, and public APIs/macros used across the driver.
- Important symbols: capability flags such as `AMDGPU_SRIOV_CAPS_IS_VF` and `AMDGPU_SRIOV_CAPS_RUNTIME`; `struct amdgpu_virt_ops` defines the host interaction surface; `struct amdgpu_virt_fw_reserve`, `struct amdgpu_vf_error_buffer`, and `struct amdgpu_virt` capture shared-memory mappings, telemetry state, and policy flags; `DECLARE_ATTR_CAP_CLASS(amdgpu_virt, AMDGPU_VIRT_CAPS_LIST)` uses `amdgpu_utils.h` to build a capability-attribute bitmap type.
- Dependency surface: includes SR-IOV message definitions from `amdgv_sriovmsg.h` and depends on many core AMDGPU types referenced by function prototypes and struct members.
- Integration role: canonical contract for all virtualization-aware code: feature tests, host-operation hooks, RAS telemetry toggles, indirect-register-access flags, and dynamic critical-region metadata.
- Risks: many convenience macros directly encode runtime policy, so misuse can easily bypass required VF restrictions; message structs with reserved-size arithmetic are protocol-sensitive and must remain layout-compatible with the host.
- Study notes: this header is the best map of virtualization concepts in the subset. Read its macros first, then use them to interpret the branches in `amdgpu_virt.c`.
