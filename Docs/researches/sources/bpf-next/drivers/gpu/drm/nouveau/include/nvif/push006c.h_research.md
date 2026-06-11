# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/push006c.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/push006c.h`
Class-specific helpers for NV06C-style DMA method packets. It defines default subchannel assignments (`PUSH006C_SUBC_*`), `PUSH_HDR()` for method/noninc headers using `NV06C_*` bitfields, and `PUSH_JUMP()` for control flow. It layers directly on `push.h` plus `cl006c.h`; integration role is packet-format specialization for engines using the NV06C command stream. Risk is that subchannel defaults are hardcoded and must match caller expectations.
