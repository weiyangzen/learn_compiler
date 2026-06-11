# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/msm_disp_snapshot_util.c

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/msm_disp_snapshot_util.c`
- Purpose: utility code for capturing/register-dumping/printing/freeing display snapshot state.
- Important symbols: `msm_disp_state_dump_regs()` reads registers in aligned 16-byte rows; `msm_disp_state_print()` prints kernel/module metadata, all blocks, then DRM atomic state; `msm_disp_capture_atomic_state()` acquires all modeset locks and duplicates state; `msm_disp_snapshot_capture_state()` asks DP/DSI/KMS modules to append blocks before capturing atomic state; `msm_disp_snapshot_add_block()` allocates and fills a named dump block.
- Dependencies: generated `UTS_RELEASE`, DRM modeset locking and atomic duplication, DP/DSI snapshot hooks, `kms->funcs->snapshot`, kernel allocators.
- Integration role: common implementation used by `msm_disp_snapshot.c` and any submodule that contributes register regions.
- Risks: register dump size padding and row-count math assume `len` is already aligned; block list growth is unchecked; snapshot captures hardware first and atomic state second, so there is still a small temporal skew.
- Study notes: register offsets are printed relative to each block base, not absolute addresses.
