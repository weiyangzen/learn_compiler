# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/uvd_v5_0.c

Source group: `group-001362-962fb1c9343d`
Grouped report: `Docs/researches/groups/group-001362-962fb1c9343d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/uvd_v5_0.c`
- VI UVD 5.0 decode driver: keeps one decode ring but switches to 64-bit BAR-style MC/ring/IB programming (`mmUVD_LMI_*_64BIT_BAR_*`), adds richer clock-gating helpers, and resets more subblocks in `uvd_v5_0_start`.
- Integrates with common UVD helpers, `VISLANDS30_IV_SRCID_UVD_SYSTEM_MESSAGE` IRQ routing, and hw init that explicitly sets clocks, ungates, enables mgcg, tests the ring, then writes semaphore timeout controls via the ring.
- Risks/study notes: IRQ state is still TODO, stop/reset paths are heavily register-sequence dependent, and this file is the transition point where later VM-mode/ENC support becomes easier but is not yet present.
