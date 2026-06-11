# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/chan.c

Source group: `group-001738-06f4c6281c12`
Grouped report: `Docs/researches/groups/group-001738-06f4c6281c12_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/chan.c`
Purpose: generic display channel object layer for EVO-style channels, including notification hookup, IO mapping, child object binding through RAMHT, lifecycle hooks, and per-channel slot reservation. Important symbols: `nvkm_disp_chan_ntfy/map`, `nvkm_disp_chan_object`, `nvkm_disp_chan_child_new/get`, `nvkm_disp_chan_init/fini/dtor`, `nvkm_disp_chan_new_()`, and wrappers `nvkm_disp_wndw_new()/nvkm_disp_chan_new()/nvkm_disp_core_new()`. Dependencies/integration: depends on `nvkm_disp_chan_func` implementations from generation files and on DMAOBJ child classes for bound objects. Risks/study notes: slot allocation is protected only by `disp->client.lock`; mismatched `pushbuf` capability checks are easy failure points; RAMHT cleanup relies on oproxy destructor execution.
