# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sienna_cichlid.c

Source group: `group-001359-051dd6eeafd2`
Grouped report: `Docs/researches/groups/group-001359-051dd6eeafd2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sienna_cichlid.c`
Purpose: defines reset-control integration for the Sienna Cichlid ASIC, specifically mode2 reset selection, suspend/restore sequencing, async reset work, and reset-control object lifetime.  
Important symbols/configuration: `sienna_cichlid_is_mode2_default()`, `sienna_cichlid_get_reset_handler()`, `sienna_cichlid_mode2_prepare_hwcontext()`, `sienna_cichlid_mode2_restore_ip()`, `sienna_cichlid_mode2_handler`, and `sienna_cichlid_reset_init()/fini()`.  
Dependencies/integration role: depends on reset-control abstractions (`amdgpu_reset_control`, `amdgpu_reset_handler`), PSP/RLC/GFXHUB/RAS helpers, IP-block suspend/resume APIs, and DPM mode2 reset implementation.  
Risks/study notes: only mode2 is wired here; the default-mode heuristic is mostly compiled out (`#if 0` block), restore ordering is strict (GFXHUB/IH/GFX/SDMA), and failures are normalized to `-EAGAIN` after recovery attempts.
