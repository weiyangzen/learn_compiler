# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/dwb.h

Source group: `group-001431-3c223e11ae97`
Grouped report: `Docs/researches/groups/group-001431-3c223e11ae97_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/dwb.h`
- Writeback/DWBC abstraction for capturing display output into memory, with scaler, CSC, OGAM, stereo, warmup, and MCIF integration.
- Important pieces are source/pipe/version enums, HDR metadata and display-setting structs, `struct dwb_caps`, `struct dwbc`, and `dwbc_funcs` for enable/disable/update, scaler/stereo/new-content control, warmup, MCIF line query, optional output CSC/OGAM programming, timestamps, and status queries.
- Integration/risk notes: connected to `resource_pool.dwbc[]`, `mcif_wb`, and HWSS writeback steps. Risks are feature skew across DWB versions, compile-time feature gates (`CONFIG_DRM_AMD_DC_FP`), and many mode fields whose legal combinations are not encoded in the types.
