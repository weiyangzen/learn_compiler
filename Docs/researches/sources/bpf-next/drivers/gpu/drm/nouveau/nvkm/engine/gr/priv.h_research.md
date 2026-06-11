# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/priv.h

Source group: `group-001744-8730e7eaa366`
Grouped report: `Docs/researches/groups/group-001744-8730e7eaa366_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/priv.h`
Purpose/integration: common private GR interface used across all GR generations in this subset. Important symbols: `nvkm_gr_ctor()`, `nv04_gr_idle()`, `struct nvkm_gr_func` with lifecycle/interrupt/tile/context-switch/class hooks, and external declarations for shared bitfield/object tables such as `nv04_gr_nsource`, `nv04_gr_object`, `nv10_gr_intr_name`, `nv10_gr_nstatus`, `nv50_data_error_names`. Risk/study note: this is the core vtable contract; understanding any generation file means mapping which `nvkm_gr_func` slots it fills.
