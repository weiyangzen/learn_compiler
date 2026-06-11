# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wimmc37b.c

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wimmc37b.c`
Implements `NVC37B` immediate window updates. `wimmc37b_point()` programs output position, `wimmc37b_update()` issues an immediate `UPDATE` with interlock-with-window state, and `wimmc37b_init_()` creates the DMAC channel and records interlock data in `wndw->interlock.wimm`. Integration role: supports position-only immediate updates decoupled from the main window channel; risk is narrow functionality and dependence on shared interlock bookkeeping being correct.
