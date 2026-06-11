# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/rmgr/interface/ia_css_rmgr.h

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/rmgr/interface/ia_css_rmgr.h`
- Top-level resource-manager header defining generic init/uninit and the macro pattern for typed sub-managers.
- It conditionally exposes inline vs extern storage classes via `__INLINE_RMGR__` and pulls in the vbuf-specific manager interface.
- Study note: this is a framework shell; only vbuf resource management is visible in this work item.
