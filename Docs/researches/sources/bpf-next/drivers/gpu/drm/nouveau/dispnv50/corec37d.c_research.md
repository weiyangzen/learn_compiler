# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/corec37d.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/corec37d.c`
- Purpose: Volta-era core backend with different notifier format, caps object mapping, explicit window ownership programming, and updated update/init sequences.
- Important symbols/config: `corec37d_wndw_owner()` assigns eight windows to heads via `WINDOW_SET_CONTROL(i)`; `corec37d_update()` uses cursor/window interlock arrays; `corec37d_caps_init()` constructs/maps a `dispCaps` object using `caps_class = GV100_DISP_CAPS`; `corec37d_init()` programs per-window format/usage bounds and sets `assign_windows = true`. Risk/study note: several `windows = 8 /*XXX*/` constants are hardcoded, so scaling assumptions are embedded.
