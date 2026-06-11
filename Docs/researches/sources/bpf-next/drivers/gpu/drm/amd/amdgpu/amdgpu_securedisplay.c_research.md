# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_securedisplay.c

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_securedisplay.c`
Purpose: provides a debugfs test interface for PSP secure-display TA commands and small helpers to prepare/interpret TA command buffers. Important symbols are `psp_securedisplay_parse_resp_status`, `psp_prep_securedisplay_cmd_buf`, `amdgpu_securedisplay_debugfs_write`, and `amdgpu_securedisplay_debugfs_init`. Dependencies/integration: uses `psp->securedisplay_context` shared memory and mutex, `psp_securedisplay_invoke`, runtime PM, and TA command/status enums from `ta_securedisplay_if.h`. Risks/study notes: the interface is debugfs-only and string-parsed with `sscanf`, runtime-PM balancing happens around the command, and visible ops are limited to “query TA” and “send ROI CRC”.
