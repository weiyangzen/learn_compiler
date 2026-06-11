# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/core.h

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/core.h`
- Purpose: central interface for display core backends. `struct nv50_core` holds the active function table, owning `nv50_disp`, DMA channel, and `assign_windows` state; `struct nv50_core_func` defines the per-generation ops surface for init, caps, notifier handling, update, window ownership, head ops, CRC ops, and output ops.
- Dependencies: pulls in `disp.h`, `atom.h`, `crc.h`, and encoder types. Integration role: this header is the contract used across `disp.c`, head code, CRC code, and output-path control. Risk/study note: many generation files reuse older helpers through this table, so behavioral differences are mostly encoded by selected function pointers.
