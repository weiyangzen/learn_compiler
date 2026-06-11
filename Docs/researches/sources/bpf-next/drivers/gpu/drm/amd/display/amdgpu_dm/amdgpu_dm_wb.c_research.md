# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_wb.c

Source group: `group-001376-c76fb78bfbc9`
Grouped report: `Docs/researches/groups/group-001376-c76fb78bfbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_wb.c`
- Purpose: DRM writeback connector support for AMD DM, including mode exposure and writeback job BO pinning.
- Important symbols/config: Supported format list is only `DRM_FORMAT_XRGB2101010`; encoder atomic check validates writeback FB size/format against CRTC mode; prepare/cleanup helpers mirror framebuffer BO reserve/pin/unpin logic.
- Dependencies/integration: Uses DRM writeback connector APIs, amdgpu BO management, and maps a writeback connector to a `dc_link` by link index.
- Risks/study notes: Format support is intentionally narrow; prepare/cleanup must be balanced exactly like scanout plane code; mode list is a fixed max resolution rather than queried from hardware capability.
