# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mxgpu_vi.h

Source group: `group-001353-7a7edc66ed29`
Grouped report: `Docs/researches/groups/group-001353-7a7edc66ed29_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mxgpu_vi.h`
- Purpose: minimal protocol/header surface for VI virtualization.
- Important symbols/configuration: `VI_MAILBOX_TIMEDOUT`, `VI_MAILBOX_RESET_TIME`, a small `enum idh_request` containing only access/reset/log-error messages, and a small `enum idh_event` containing only clear/access-ready/FLR events.
- Dependencies: consumed by `mxgpu_vi.c`; declares the exported `xgpu_vi_virt_ops` and mailbox/golden-register setup functions.
- Integration role: defines the ABI shape expected by the VI mailbox code and higher-level AMDGPU virtualization glue.
- Risks: like the NV header, it uses generic `IDH_*` enum constants that would clash if co-included with another mailbox header; the sparse protocol surface means feature expansion happens elsewhere rather than through this interface.
- Study notes: this header makes the VI/NV split explicit: same conceptual mailbox flow, but very different capability sets and timeout policies.
