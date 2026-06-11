# Research: sources/bpf-next/include/drm/drm_gem_dma_helper.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_gem_dma_helper.h`
Defines DMA-backed GEM objects (`drm_gem_dma_object`), object helper functions, default driver-op macros, and DMA-specific file-op helpers. Important fields are `dma_addr`, imported-buffer `sgt`, `vaddr`, and `map_noncoherent`; key functions cover create/free/print/sgtable/vmap/mmap, dumb buffer creation, and PRIME import variants including virtual-address-preserving import. It depends on GEM, file/ioctl helpers, DMA-buf scatterlists, and `CONFIG_MMU`. Integration role is a turn-key memory backend for simple DMA-capable display drivers. Risks are import semantics (`sgt` may be multi-entry but DMA-contiguous), coherency handling, and choosing the correct driver macro when imported buffers need CPU mappings.
