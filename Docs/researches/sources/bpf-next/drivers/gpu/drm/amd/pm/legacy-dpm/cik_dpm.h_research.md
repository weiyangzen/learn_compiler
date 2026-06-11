# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/cik_dpm.h

Source group: `group-001581-cfb63d7282f0`
Grouped report: `Docs/researches/groups/group-001581-cfb63d7282f0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/cik_dpm.h`
This is a narrow declaration header for one exported legacy PM IP block descriptor:

- `extern const struct amdgpu_ip_block_version kv_smu_ip_block;`

Purpose and integration:
- Lets other compilation units reference the Kaveri SMU IP block descriptor without defining it here.
- Despite the filename `cik_dpm.h`, the visible symbol is `kv_smu_ip_block`, which ties this header to legacy CIK/KV power-management plumbing.

Risks and study notes:
- Very thin header; the main risk is naming/context confusion because the file name and exported symbol are not obviously aligned.
- To understand its real role, the next step is finding where `kv_smu_ip_block` is defined and registered.
