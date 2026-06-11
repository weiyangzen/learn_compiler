# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/rmgr/interface/ia_css_rmgr_vbuf.h

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/rmgr/interface/ia_css_rmgr_vbuf.h`
- Declares the vbuf resource-pool/handle types and the typed resource-manager operations for them.
- Important structs: `ia_css_rmgr_vbuf_handle` (`vptr`, refcount, size) and `ia_css_rmgr_vbuf_pool` (copy-on-write, recycle, size, index, handle table). It also declares global pools `vbuf_ref`, `vbuf_write`, and `hmm_buffer_pool`.
- Study note: implementation is not shown here, so only the API/lifetime model is visible: pooled handles plus explicit retain/release refcounting.
