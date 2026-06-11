# Research: sources/bpf-next/drivers/iommu/iommufd/iova_bitmap.c

Source group: `group-002053-50bc7118f210`
Grouped report: `Docs/researches/groups/group-002053-50bc7118f210_research.md`

## `sources/bpf-next/drivers/iommu/iommufd/iova_bitmap.c`
- Purpose: implements an exported helper object that pins user bitmap pages in windows and lets callers mark IOVA ranges by setting bits in that userspace bitmap.
- Important symbols: `struct iova_bitmap` tracks the full logical bitmap plus the currently pinned window; `struct iova_bitmap_map` tracks pinned pages, base IOVA, bit granularity, and offsets; `iova_bitmap_alloc()`, `iova_bitmap_free()`, `iova_bitmap_for_each()`, and `iova_bitmap_set()` are the public entrypoints.
- Core behavior: the code translates IOVA offsets into `u64` bitmap indices, pins only a bounded chunk of the user bitmap at a time with `pin_user_pages_fast(FOLL_WRITE)`, and advances the window lazily when `iova_bitmap_set()` touches an unmapped range.
- Dependencies: uses page-pinning, `kmap_local_page()`, and generic bitmap helpers; exports symbols in namespace `"IOMMUFD"` for other iommufd components.
- Integration role: supports dirty or range-reporting style flows where kernel code needs to mark arbitrary IOVA ranges back into a userspace-provided bitmap without permanently pinning the entire bitmap buffer.
- Risks: failure to pin the next bitmap window makes `iova_bitmap_set()` silently return without marking remaining bits; overflow handling depends on callers providing sane `iova`, `length`, and `page_size`; `iova_bitmap_for_each()` currently just invokes the callback once for the whole range, so callers must rely on `iova_bitmap_set()` for internal windowing.
- Study notes: the key design idea is “windowed pinning” of the bitmap itself, not of the tracked IOVA space; `mapped_base_index` and `mapped_total_index` are the main state variables to follow.
