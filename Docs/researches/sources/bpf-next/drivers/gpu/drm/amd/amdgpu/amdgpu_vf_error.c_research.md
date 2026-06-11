# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vf_error.c

Source group: `group-001331-5709d7636169`
Grouped report: `Docs/researches/groups/group-001331-5709d7636169_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vf_error.c`
- Purpose: records and forwards VF-side error events to the PF/hypervisor in SR-IOV mode.
- Important symbols: `amdgpu_vf_error_put` appends an encoded error triple `(code, flags, data)` into a ring-like fixed buffer; `amdgpu_vf_error_trans_all` drains unread entries and emits them through `virt.ops->trans_msg` using `IDH_LOG_VF_ERROR`.
- Dependency surface: depends on SR-IOV detection, `adev->virt.vf_errors`, and virtualization mailbox transport ops from `mxgpu_ai.h`.
- Integration role: lightweight error telemetry bridge for VF initialization/runtime failures that the host may collect.
- Risks: fixed buffer depth `AMDGPU_VF_ERROR_ENTRY_SIZE` means old entries are overwritten on overflow; sender and collector rely on matching mailbox packing macros and host protocol.
- Study notes: this file is intentionally tiny; meaningful behavior lives in the host-side transport and in call sites that decide which failures are worth reporting.
