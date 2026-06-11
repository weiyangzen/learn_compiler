# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/lut.h

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/lut.h`
Small interface for LUT buffer ownership. `struct nv50_lut` is just `nvif_mem mem[2]`, exposing init/fini/load helpers used by head/window code. Integration role is shared state between atomic color-management code and hardware-specific upload routines; risk is that all layout semantics are implicit in callers, not encoded in the type.
