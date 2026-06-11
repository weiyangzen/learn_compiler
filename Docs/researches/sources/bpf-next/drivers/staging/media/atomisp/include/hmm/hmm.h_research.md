# Research: sources/bpf-next/drivers/staging/media/atomisp/include/hmm/hmm.h

Source group: `group-003319-cffd7cfeda81`
Grouped report: `Docs/researches/groups/group-003319-cffd7cfeda81_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/include/hmm/hmm.h`
- Purpose: public API for AtomISP HMM, the memory manager that hands out ISP-visible virtual addresses and supports CPU-side load/store/mmap/vmap operations on those buffers.
- Important symbols/configuration: `hmm_alloc`, `hmm_create_from_vmalloc_buf`, `hmm_free`; data-path helpers `hmm_load`, `hmm_store`, `hmm_set`, `hmm_flush`; address translation via `hmm_virt_to_phys`; mapping helpers `hmm_vmap`, `hmm_vunmap`, `hmm_mmap`; sentinel values `mmgr_NULL` and `mmgr_EXCEPTION`.
- Dependencies: layered on `hmm_common.h`, `hmm_bo.h`, and `ia_css_types.h`; the concrete buffer-object backend is exposed as `extern struct hmm_bo_device bo_device`.
- Integration role: this is the high-level memory API likely used by ISP/CSS code that wants an `ia_css_ptr` rather than direct Linux pages or DMA mappings.
- Risks and study notes: comments repeatedly require `virt` to be the exact start address returned by HMM for `vmap`/`mmap`; callers must distinguish ISP virtual addresses from kernel pointers; flushing exists at multiple layers (`hmm_flush` and `hmm_flush_vmap`), which suggests cache coherency is a real integration concern.
