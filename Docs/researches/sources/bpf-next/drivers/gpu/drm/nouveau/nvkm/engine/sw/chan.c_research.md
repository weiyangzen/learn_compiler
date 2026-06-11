# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sw/chan.c

Source group: `group-001745-55e05c16666f`
Grouped report: `Docs/researches/groups/group-001745-55e05c16666f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sw/chan.c`
Common software-channel object implementation. `nvkm_sw_chan_mthd()` handles generic no-op `0x0000` and page-flip event `0x0500`, then delegates to channel-specific method handlers; ctor/dtor manage event state and membership in the engine channel list. Integration is with `nvkm_event` and per-generation SW classes; risk is that event semantics are intentionally sparse and method coverage is mostly downstream-specific.
