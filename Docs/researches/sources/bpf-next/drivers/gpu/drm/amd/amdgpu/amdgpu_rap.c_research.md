# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_rap.c

Source group: `group-001327-334fdad0dfeb`
Grouped report: `Docs/researches/groups/group-001327-334fdad0dfeb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_rap.c`
- Purpose: debugfs test hook for RAP TA validation commands.
- Important symbols: `amdgpu_rap_debugfs_write()` accepts a small opcode string, powers up the device, disables GFXOFF, invokes `psp_rap_invoke()`, and logs success or detailed failure fields from `ta_rap_shared_memory`; `amdgpu_rap_debugfs_init()` creates `rap_test`.
- Configuration: only opcode `2` (`TA_CMD_RAP__VALIDATE_L0`) is supported. The file is debugfs-only and requires the RAP TA context to already be initialized.
- Dependencies: PM runtime, GFXOFF control, PSP RAP invoke path, debugfs, TA RAP shared-memory definitions.
- Integration role: ad hoc validation/diagnostic entry point for RAP policy checking.
- Risks: input handling is very narrow (`size == 2` assumption). The interface prints diagnostics to kernel logs rather than returning structured data. It also depends on RAP TA not supporting GFXOFF.
- Study notes: this file is a good example of how higher-level code prepares runtime state before invoking a TA that has power-state constraints.
