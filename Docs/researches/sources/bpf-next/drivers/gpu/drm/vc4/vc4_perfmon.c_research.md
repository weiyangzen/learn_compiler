# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_perfmon.c

Source group: `group-001821-8103c694ff4e`
Grouped report: `Docs/researches/groups/group-001821-8103c694ff4e_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_perfmon.c`
- Purpose: per-file lifecycle and ioctl handling for VC4 V3D performance monitors, limited to hardware generations `<= VC4_GEN_4`.
- Important symbols/deps: `vc4_perfmon_get/put` refcount objects, `vc4_perfmon_start/stop` program `V3D_PCTRS/PCTRC/PCTRE`, `vc4_perfmon_find` uses `xarray`, and the create/destroy/get-values ioctls validate event IDs and marshal user buffers with `copy_to_user()`.
- Risks/study notes: only one `vc4->active_perfmon` can exist at a time; counter values are accumulated only when `vc4_perfmon_stop(..., capture=true)` runs, so `GET_VALUES` does not itself latch hardware and can report stale values if callers misunderstand the sequencing.
