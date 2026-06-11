# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc15.c

Source group: `group-001360-c62ba804c705`
Grouped report: `Docs/researches/groups/group-001360-c62ba804c705_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc15.c`
- Purpose: common SoC bring-up/support layer for GFX9-era AMD GPUs/APUs. It binds `amdgpu_asic_funcs` and `amd_ip_funcs`, exposes register access helpers, reset selection, doorbell setup, PCIe counters, clock/power gating hooks, and per-IP-version video codec capability tables.
- Important symbols/configuration: `soc15_query_video_codecs`, `soc15_asic_reset_method`, `soc15_asic_reset`, `soc15_common_early_init`, `soc15_common_hw_init`, `soc15_program_register_sequence`, `soc15_get_pcie_usage`, `vega10_common_ip_block`, and the three ASIC func tables `soc15_asic_funcs`, `vega20_asic_funcs`, `aqua_vanjaram_asic_funcs`.
- Dependencies: heavily depends on `adev->nbio/df/hdp/smuio/gfx/ras` function tables, `amdgpu_ip_version()`, SR-IOV helpers, RAS/XGMI state, and `SOC15_*` register macros from `soc15_common.h`. Uses many generated offset/shmask headers to make register names ABI-stable.
- Integration role: this is the dispatch point that maps GC/NBIO/MP/UVD/VCE IP versions to device behavior: clock-gating flags, power-gating flags, external revision IDs, reset policy, codec exposure, and late init of doorbells/mailboxes/interrupt routing.
- Risks: many branches are version-fragile and table-driven; missing an `IP_VERSION()` case yields `-EINVAL` or wrong feature exposure. Several routines are stubs or placeholders (`soc15_read_disabled_bios`, UVD/VCE clock setters, powergating setter), so callers must tolerate partial implementation. Reset choice mixes module params, PSP/PMFW revisions, APU flags, and XGMI topology, which is a high-regression area.
- Study notes: pay attention to how `adev->cg_flags`, `adev->pg_flags`, and `adev->external_rev_id` are assigned per GC IP version; that is the central hardware capability matrix. The allowed register read list is also security-relevant because it constrains debug register access.
