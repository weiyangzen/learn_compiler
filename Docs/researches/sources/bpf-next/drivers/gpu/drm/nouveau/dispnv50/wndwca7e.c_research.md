# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wndwca7e.c

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wndwca7e.c`
Blackwell-era window backend for `NVCA7E`. It drops CTXDMA-style image/notifier/ILUT handles in favor of explicit physical address high/low methods, retains shared ILUT generation from c57e, and uses older `wndwc37e_update()`/blend helpers. Integration role: newest scanout window programming path; risks are strong assumptions about physical NVM addressing, separate `kind` encoding for pitch vs blocklinear, and reuse of older update logic against a new class.
