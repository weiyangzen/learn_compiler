# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/priv.h

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/priv.h`
Private display-engine umbrella header exposing `struct nvkm_disp_func`, lifecycle helpers, supervisor hooks, interrupt helpers, and userspace object constructors. It defines the per-generation plug points for heads/windows/DAC/SOR/PIOR enumeration and creation, plus the exported user-class table used by `udisp.c`. Dependencies are core engine/enum types and forward declarations only; integration role is to define the internal display-engine interface boundary. Risk is mostly architectural: many generation files only populate subsets of this table, so reading call sites is necessary to know which hooks are mandatory vs optional.
