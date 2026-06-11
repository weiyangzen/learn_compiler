# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c

Source group: `group-001346-5d70fa049aae`
Grouped report: `Docs/researches/groups/group-001346-5d70fa049aae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c`
- Purpose: GFXHUB 2.1 backend, largely extending v2.0 with SR-IOV handling, UTCL2 harvest programming, mode2 register save/restore, and halt sequencing.
- Important symbols/config: `gfxhub_v2_1_funcs`, `gfxhub_v2_1_utcl2_harvest`, `gfxhub_v2_1_save_regs`, `gfxhub_v2_1_restore_regs`, `gfxhub_v2_1_halt`, Yellow Carp harvest register define.
- Dependencies: GC 10.3.0 headers, `amdgpu_ip_version`, shader-array disable registers, `adev->gmc` save slots, GRBM idle polling.
- Integration role: selected by `gmc_v10_0.c` for many 10.3.x parts; it supports suspend/restore-style flows and harvested-SA programming before broader GMC init.
- Risks: save/restore manually mirrors a long register list and fixed context counts; omissions would break mode2 recovery. Harvest logic only applies to select IP versions and depends on correct SA bitmap sizing.
- Study notes: compared to v2.0, the visible deltas are operational hardening, not core VM model changes.
