# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_2.c

Source group: `group-001346-5d70fa049aae`
Grouped report: `Docs/researches/groups/group-001346-5d70fa049aae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_2.c`
- Purpose: full GFXHUB 1.2 backend for multi-XCC VM/GART programming, fault policy, hub init, XGMI probing, and XCP suspend/resume hooks.
- Important symbols/config: `gfxhub_v1_2_funcs`, `gfxhub_v1_2_xcp_funcs`, per-XCC helpers (`*_xcc_*`), VM register defaults `regVM_L2_CNTL3_DEFAULT`/`CNTL4_DEFAULT`, `gfxhub_v1_2_per_process_xnack_support`.
- Dependencies: heavy use of SOC15 register macros, `amdgpu_vmhub`, `amdgpu_xcp_ip_funcs`, `NUM_XCC`, `for_each_inst`, SR-IOV checks, `adev->gmc.translate_further`, `adev->gmc.pdb0_bo`, `adev->aid_mask`.
- Integration role: this is the most complete hub implementation in the subset; it initializes hub register offsets, enables/disables GART, programs system apertures/TLB/L2/VMIDs, exposes XGMI node info, and supports partial-instance resume/suspend.
- Risks: many conditionals depend on SR-IOV, APUs, XGMI-to-CPU, translate-further, and per-process XNACK; mistakes here can misprogram address apertures or fault retry semantics. `gfxhub_v1_2_get_xgmi_info` hardcodes 8-node limits.
- Study notes: the design pattern is “hub function table + per-instance register stride metadata”; compare it against v2/v3 backends to see which behaviors became standardized.
