# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/si.c

Source group: `group-001359-051dd6eeafd2`
Grouped report: `Docs/researches/groups/group-001359-051dd6eeafd2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/si.c`
Purpose: Southern Islands (SI) family common bring-up/orchestration for Tahiti, Pitcairn, Verde, Oland, and Hainan; it wires low-level register accessors, reset behavior, video capability reporting, PCIe/ASPM tuning, clock programming for UVD/VCE, golden-register programming, and IP block composition.  
Important symbols/configuration: large per-ASIC register sequences (`*_golden_registers`, `*_golden_rlc_registers`, `*_mgcg_cgcg_init`, `verde_pg_init`), `si_asic_funcs`, `si_common_ip_funcs`, `si_common_ip_block`, `si_set_ip_blocks()`, and codec tables used by `si_query_video_codecs()`.  
Dependencies/integration role: depends heavily on generated register headers (`*_d.h`, `*_sh_mask.h`), core `amdgpu` helpers/macros (`RREG32`, `WREG32`, `amdgpu_device_program_register_sequence`, IP-block add/resume/init helpers), PCI/DRM infrastructure, and sibling SI IP blocks (`gmc_v6_0`, `gfx_v6_0`, `si_dma`, `si_ih`, `si_smu`, DCE/DC, UVD/VCE).  
Risks/study notes: much of the logic is hardcoded register programming with chip-ID switches, so mistakes are board/stepping sensitive; reset support is effectively “full reset only”, many delays/polls are timeout based, and register-read exposure is intentionally whitelisted (`si_allowed_read_registers`) to avoid unsafe debug access.
