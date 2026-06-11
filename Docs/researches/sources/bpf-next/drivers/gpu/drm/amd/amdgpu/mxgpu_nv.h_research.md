# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.h

Source group: `group-001353-7a7edc66ed29`
Grouped report: `Docs/researches/groups/group-001353-7a7edc66ed29_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.h`
- Purpose: protocol and register definition header for the NV mailbox path.
- Important symbols/configuration: timeout/retry constants (`NV_MAILBOX_POLL_ACK_TIMEDOUT`, `NV_MAILBOX_POLL_MSG_TIMEDOUT`, `NV_MAILBOX_POLL_FLR_TIMEDOUT`, `NV_MAILBOX_POLL_MSG_REP_MAX`); richer `enum idh_request`/`enum idh_event` sets than VI, including RAS, CPER dump, bad-page, and remote-command messages; register offsets for mailbox control, TX/RX payload DWORDs, and interrupt control.
- Dependencies: consumed by `mxgpu_nv.c`; assumes `struct amdgpu_device` and `struct amdgpu_virt_ops` are already available from AMDGPU headers.
- Integration role: this is effectively the VF/PF mailbox ABI for Navi virtualization. The numeric enum values and register offsets are part of the contract shared with the host/hypervisor path.
- Risks: protocol values are hard-coded ABI numbers, so changes are compatibility-sensitive; the control-byte macros (`NV_MAIBOX_*`) are byte-oriented and easy to misuse; this header defines generic enum names (`IDH_*`) that would collide with the VI header if both were included in one translation unit.
- Study notes: compared with `mxgpu_vi.h`, NV extends the protocol from basic access/reset signaling into a broader service channel for runtime error handling and init-data negotiation.
