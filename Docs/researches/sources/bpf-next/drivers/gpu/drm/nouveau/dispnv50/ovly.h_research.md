# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/ovly.h

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/ovly.h`
Public overlay-plane interface. It exposes generation-specific constructors, shared helpers (`ovly507e_*`, `ovly827e_ntfy_*`), supported format tables, and the common `nv50_ovly_new()`. Integration role is wiring overlay backends into the generic display code; study note: many “shared” helpers live in `ovly507e.c` and are reused upward.
