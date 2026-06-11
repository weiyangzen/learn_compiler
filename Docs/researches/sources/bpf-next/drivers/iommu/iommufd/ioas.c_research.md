# Research: sources/bpf-next/drivers/iommu/iommufd/ioas.c

Source group: `group-002053-50bc7118f210`
Grouped report: `Docs/researches/groups/group-002053-50bc7118f210_research.md`

## `sources/bpf-next/drivers/iommu/iommufd/ioas.c`
- Purpose: implements IOAS lifecycle and user ioctl handlers for allocating an IO address space, querying/setting allowed IOVA ranges, mapping/unmapping memory, copying mappings between IOASes, process-accounting migration, and per-IOAS options.
- Important symbols: `iommufd_ioas_alloc()`/`iommufd_ioas_destroy()` manage `struct iommufd_ioas`; `iommufd_ioas_alloc_ioctl()` publishes a new object only after responding; `iommufd_ioas_map()`, `iommufd_ioas_map_file()`, `iommufd_ioas_copy()`, and `iommufd_ioas_unmap()` are the main mapping ABI entrypoints; `conv_iommu_prot()` translates UAPI map flags to `IOMMU_*` protections with `IOMMU_CACHE` always set.
- Configuration and ABI details: most ioctls reject nonzero reserved fields and unsupported flags with `-EOPNOTSUPP`; address/length inputs are checked against `ULONG_MAX`; map operations require at least one of readable/writeable; `IOMMU_IOAS_MAP_FIXED_IOVA` controls whether `IOPT_ALLOC_IOVA` is passed down.
- Dependencies: heavy reliance on `io_pagetable` helpers such as `iopt_map_user_pages()`, `iopt_map_file_pages()`, `iopt_map_pages()`, `iopt_unmap_*()`, `iopt_set_allow_iova()`, and `iopt_get_pages()`; object lifetime is mediated by `iommufd_get_ioas()`, `iommufd_put_object()`, and object-finalize/abort helpers from the core.
- Integration role: this is the user-facing IOAS control layer between UAPI `struct iommu_*` commands and the lower `io_pagetable` implementation; it also coordinates with per-context locking via `ioas_creation_lock` and with all IOASes in `iommufd_ioas_change_process()`.
- Concurrency and accounting: `iommufd_take_all_iova_rwsem()` takes every IOAS `iova_rwsem` under `ioas_creation_lock` in ID order to safely retarget `pages->source_mm/source_user/source_task`; `need_charge_update()`, `charge_current()`, and `change_mm()` adjust pinned-page accounting ownership across processes.
- Risks: `iommufd_ioas_change_process()` is intentionally global and lock-heavy; mistakes here can corrupt pinned-page accounting across shared `iopt_pages`; `iommufd_ioas_load_iovas()` builds an interval tree from user input and must reject overlaps correctly; unmap-all destroy path assumes `iopt_unmap_all()` only returns `0` or `-ENOENT`.
- Study notes: follow the call chain from map/copy/unmap ioctls into `pages.c` and `io_pagetable`; the `allow_iovas` path is worth studying because it uses a swap-style tree update to make allowed-range replacement atomic.
