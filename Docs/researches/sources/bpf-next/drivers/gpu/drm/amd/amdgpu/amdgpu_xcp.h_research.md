# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_xcp.h

Source group: `group-001333-1ecd298d0a0d`
Grouped report: `Docs/researches/groups/group-001333-1ecd298d0a0d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_xcp.h`
- Declares the XCP partitioning model for AMDGPU: partition modes, per-partition IP/resource metadata, the `amdgpu_xcp` object, and the top-level `amdgpu_xcp_mgr`.
- Key symbols are `MAX_XCP`, `XCP_INST_MASK()`, `enum AMDGPU_XCP_IP_BLOCK`, `enum amdgpu_xcp_res_id`, `struct amdgpu_xcp_mgr_funcs`, and the exported lifecycle/scheduler/sysfs helpers such as `amdgpu_xcp_mgr_init()`, `amdgpu_xcp_switch_partition_mode()`, and `amdgpu_xcp_select_scheds()`. It depends on DRM scheduling state, `amdgpu_ctx`, Linux kobjects, mutexes, and xarrays.
- Integration role: this is the contract that ASIC-specific code fills via `amdgpu_xcp_mgr_funcs` to describe how GFX/SDMA/VCN instances are split across compute partitions. Risk/study note: mode sentinels include negative values (`AMDGPU_XCP_MODE_NONE`, `..._TRANS`) while `amdgpu_xcp_cfg.mode` is `u8`, so any direct storage/comparison against signed sentinels needs care.
