# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/atom.h

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/atom.h`
- Purpose: Atomic state container definitions for NV50 display heads and windows.
- Important symbols/configuration: `struct nv50_atom`, `struct nv50_head_atom`, `struct nv50_wndw_atom`, helper accessors `nv50_head_atom_get*()`, `nv50_head_atom_get_encoder()`. State includes mode timing, LUTs, dither, procamp, window images/scaling/blending, sema/notifier state, and per-block dirty masks.
- Dependencies/integration: Extends DRM atomic state structs and is consumed by NV50 head/window/base channel implementations. Includes CRC state via `crc.h`.
- Risks: Dense packed bitfields and dirty-mask bookkeeping make correctness sensitive to partial updates; many fields mirror hardware command payload formats.
- Study notes: This is the in-memory transaction model for NV50 display updates. The `set/clr` masks are as important as the payload fields.
