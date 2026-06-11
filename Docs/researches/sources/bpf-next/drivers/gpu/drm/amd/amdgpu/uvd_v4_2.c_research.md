# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/uvd_v4_2.c

Source group: `group-001362-962fb1c9343d`
Grouped report: `Docs/researches/groups/group-001362-962fb1c9343d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/uvd_v4_2.c`
- CIK UVD 4.2 implementation, structurally close to v3.1: same single decode ring model, same basic `start/stop`, MC programming, fence/IB emission, and mgcg/DCM helpers, but without the explicit firmware key-validation path.
- `early_init` hard-fails when `!amdgpu_dpm`, so this generation assumes DPM is required to ungate UVD; `sw_init` registers legacy IRQ `124`, builds one `"uvd"` ring, and `set_powergating_state` is the first visible UVD path here that actually touches PGFSM/SMC state when DPM is off.
- Risks/study notes: `set_interrupt_state` and `set_clockgating_state` are TODO/no-op, register programming still relies on hard-coded literals, and behavior differences from v3.1 are subtle enough that regressions are easy when backporting.
