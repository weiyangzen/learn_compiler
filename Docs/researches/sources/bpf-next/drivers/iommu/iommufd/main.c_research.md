# Research: sources/bpf-next/drivers/iommu/iommufd/main.c

Source group: `group-002053-50bc7118f210`
Grouped report: `Docs/researches/groups/group-002053-50bc7118f210_research.md`

## `sources/bpf-next/drivers/iommu/iommufd/main.c`
- Purpose: core module/file-operations implementation for `/dev/iommu` and optional `/dev/vfio/vfio`, including object allocation/removal, ioctl dispatch, mmap support, and module init/exit.
- Important symbols: `_iommufd_object_alloc()`, `_iommufd_object_alloc_ucmd()`, `iommufd_object_finalize()`, `iommufd_object_abort[_and_destroy]()`, `iommufd_get_object()`, and `iommufd_object_remove()` implement the object lifetime framework; `iommufd_ioctl_ops[]` defines the ioctl table; `iommufd_fops_open/release/ioctl/mmap` expose the file ABI.
- Configuration and ABI details: ioctl dispatch validates command number, user-reported struct size, and minimum initialized tail field via `copy_struct_from_user`; `IOMMU_OPTION` is split between global `RLIMIT_MODE` and IOAS-local `HUGE_PAGES`; `CONFIG_IOMMUFD_TEST` conditionally adds `IOMMU_TEST_CMD`.
- Dependencies: uses `iommufd_private.h` object types and destroy callbacks, `io_pagetable.h`, and `iommufd_test.h`; VFIO fallback goes through `iommufd_vfio_ioctl()` when an ioctl number is outside the iommufd range.
- Integration role: this is the top-level control plane. Every object type registers destroy/abort hooks in `iommufd_object_ops[]`, every userspace ioctl comes through here, and exported helpers `iommufd_ctx_from_file/fd/get/put()` let other kernel code acquire an iommufd context.
- Concurrency/lifetime model: objects reserve xarray IDs before publication; `wait_cnt` coordinates deterministic destruction for externally referenced objects; release walks the object graph by repeatedly destroying leaf objects with `users == 1`.
- Risks: object lifetime is subtle, especially the interaction of `users`, `wait_cnt`, tombstones, per-object file references, and abort paths; any mismatch between `destroy` and `abort` semantics will break cleanup. `mmap` relies on maple-tree bookkeeping and exact `vm_pgoff` matching.
- Study notes: start here for control flow, then branch into `ioas.c`, `viommu.c`, `pages.c`, and VFIO compatibility. The comments around `wait_cnt` are central to understanding the internal ownership model.
