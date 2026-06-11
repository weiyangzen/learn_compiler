# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wndwc67e.c

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wndwc67e.c`
Minor variant over `wndwc57e`, primarily changing `image_set()` to omit explicit memory-layout programming. It reuses all ILUT/CSC/blend/update helpers from c57e/c37e and only changes the constructor vtable. Integration role: Ampere-class window backend with small class ABI differences; risk is that sharing nearly everything hides whether omitted layout bits are truly fixed by hardware.
