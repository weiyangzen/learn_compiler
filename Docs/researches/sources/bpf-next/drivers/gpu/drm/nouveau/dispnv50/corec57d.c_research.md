# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/corec57d.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/corec57d.c`
- Purpose: Turing/Ampere-style core init variant using `c57d` registers but sharing Volta notifier/caps/update/window-owner logic.
- Key details: `corec57d_init()` programs `WINDOW_SET_WINDOW_*_USAGE_BOUNDS` with `ILUT_ALLOWED` instead of earlier `INPUT_LUT` naming; function table keeps `caps_class = GV100_DISP_CAPS`, `corec37d_*` notifier/update helpers, `headc57d`, and `crcc57d`. Risk/study note: core init is the main changed codepath; most synchronization behavior remains inherited from `c37d`.
