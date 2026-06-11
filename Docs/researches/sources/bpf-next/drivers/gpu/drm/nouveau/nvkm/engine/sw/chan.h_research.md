# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sw/chan.h

Source group: `group-001745-55e05c16666f`
Grouped report: `Docs/researches/groups/group-001745-55e05c16666f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sw/chan.h`
Private SW-channel structure and vtable. Key ABI is `struct nvkm_sw_chan` with event support and `NVKM_SW_CHAN_EVENT_PAGE_FLIP`, plus `nvkm_sw_chan_func` hooks for destructor and method handling.
