# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/sorc37d.c

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/sorc37d.c`
Modern SOR backend for `NVC37D`. `sorc37d_ctrl()` emits control words over a `c37b` push channel, and `sorc37d_get_caps()` reads a MMIO-like capability register from `disp->caps`. Integration role is the current-style output controller for newer display engines; risk is raw magic offset `0x000144 + or*8`, which is easy to drift from hardware docs.
