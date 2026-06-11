# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hmm/hmm.c

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hmm/hmm.c`
Top-level host memory manager for ISP virtual memory. Important globals are `bo_device`, `dummy_ptr`, and `hmm_initialized`; key flows are init/cleanup, lazy allocation via `__hmm_alloc`, BO-backed read/write/set paths using `vmap` or `kmap_local_page`, cache flushing, address translation, mmap, and host mapping helpers. Major risks are lazy init races, the special reservation of virtual address `0`, heavy dependence on correct cache flush behavior, and error handling that logs but often recovers by fallback path.
