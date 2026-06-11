# Research: sources/bpf-next/drivers/gpu/drm/amd/acp/include/acp_gfx_if.h

Source group: `group-001317-93165e496d8c`
Grouped report: `Docs/researches/groups/group-001317-93165e496d8c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/acp/include/acp_gfx_if.h`
Internal ACP/graphics interface header exporting `amd_acp_hw_init()` and pulling in `cgs_common.h` for `struct cgs_device`. Its purpose is just to define the callable ACP init contract for neighboring AMDGPU code. Integration role is lightweight header glue. Risk is minimal; study note: any broader ACP behavior must live outside this header because it only exposes one function.
