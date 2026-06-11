# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vce_v2_0.c

Source group: `group-001362-962fb1c9343d`
Grouped report: `Docs/researches/groups/group-001362-962fb1c9343d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vce_v2_0.c`
- VCE 2.0 backend keeps the two-ring model but drops the signature path, adds 40-bit BAR MC programming, and separates software versus dynamic MGCG control through `vce_v2_0_set_sw_cg`, `vce_v2_0_set_dyn_cg`, and `vce_v2_0_enable_mgcg`.
- Integrates with `amdgpu_vce_*`, legacy IRQ `167`, DPM/clock helpers, and a simpler `mc_resume`; `hw_init` sets clocks, enables MGCG, and tests both rings, while `soft_reset` toggles `SRBM_SOFT_RESET.SOFT_RESET_VCE`.
- Risks/study notes: `hw_fini` only cancels idle work and does not itself stop hardware, status polling uses coarse busy/LMI heuristics, and the gating code is still mostly opaque bitfield twiddling.
