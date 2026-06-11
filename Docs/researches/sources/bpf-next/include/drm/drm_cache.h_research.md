# Research: sources/bpf-next/include/drm/drm_cache.h

Source group: `group-003716-667ffd2f65d2`
Grouped report: `Docs/researches/groups/group-003716-667ffd2f65d2_research.md`

## `sources/bpf-next/include/drm/drm_cache.h`
- Purpose: cache-management and write-combine capability helpers for DRM memory handling.
- Important symbols: flushing helpers (`drm_clflush_pages`, `drm_clflush_sg`, `drm_clflush_virt_range`), `drm_need_swiotlb()`, architecture policy helper `drm_arch_can_wc_memory()`, early init `drm_memcpy_init_early()`, and `drm_memcpy_from_wc()`.
- Dependencies: `linux/scatterlist.h`, `struct page`, `struct sg_table`, `struct iosys_map`, and build-time architecture config macros.
- Integration role: low-level support for GEM/TTM/buffer-management code that needs explicit cache maintenance or optimized copies from write-combined mappings.
- Risks: architecture behavior is explicitly non-uniform. `drm_arch_can_wc_memory()` disables WC on PPC, Loongson64 MIPS, ARM/ARM64, and LoongArch for coherence reasons; assuming x86-like behavior on those platforms would corrupt data. These APIs are inherently performance- and correctness-critical around DMA.
- Study notes: the long ARM/ARM64 comment explains a hardware-coherency design assumption in the DRM stack. It is one of the clearest statements of cross-arch caveats in this subset.
