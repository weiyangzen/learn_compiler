# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v6_0.c

Source group: `group-001346-5d70fa049aae`
Grouped report: `Docs/researches/groups/group-001346-5d70fa049aae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v6_0.c`
- Purpose: older Southern Islands GMC implementation, including MC firmware loading, blackout/reset flow, legacy VM/GART programming, fault decode, and clock-gating controls.
- Important symbols/config: `gmc_v6_0_ip_block`, `gmc_v6_0_gmc_funcs`, `gmc_v6_0_init_microcode`, `gmc_v6_0_mc_load_microcode`, `gmc_v6_0_gart_enable`, `gmc_v6_0_soft_reset`, clock-gating helpers, `MODULE_FIRMWARE(...)`.
- Dependencies: legacy register headers (`bif`, `oss`, `gmc`, `dce`), firmware blob format `mc_firmware_header_v1_0`, old IRQ client IDs, `amdgpu_ucode`, VM fault stop policy.
- Integration role: self-contained pre-SOC15 GMC block; it directly handles MC training firmware, register programming, legacy VM contexts, and power/reset control rather than delegating to separate hub backends.
- Risks: highly stateful hardware sequencing around blackout, MC firmware, and soft reset; failures can lock memory access. VM fault logic is much simpler and legacy-specific, with only one visible gfxhub-like path and limited PTE feature support.
- Study notes: this file is a useful contrast point: newer generations factor hub logic into versioned gfxhub/mmhub backends, while v6.0 keeps almost everything inside one monolithic GMC implementation.
