# Research: sources/bpf-next/drivers/iommu/iommufd/iommufd_private.h

Source group: `group-002053-50bc7118f210`
Grouped report: `Docs/researches/groups/group-002053-50bc7118f210_research.md`

## `sources/bpf-next/drivers/iommu/iommufd/iommufd_private.h`
- Purpose: central private header for iommufd core types, object helpers, internal APIs, and cross-file contracts.
- Important symbols: `struct iommufd_ctx` is the per-file descriptor state with object/group xarrays, `ioas_creation_lock`, mmap maple tree, SW MSI state, and compatibility mode fields; `struct io_pagetable` defines the main mapping state and locking order; `struct iommufd_ioas`, `struct iommufd_hw_pagetable`, `struct iommufd_hwpt_paging`, `struct iommufd_hwpt_nested`, `struct iommufd_device`, `struct iommufd_access`, `struct iommufd_fault`, `struct iommufd_veventq`, and related inline accessors are the main internal object model.
- Object model details: allocation macros require embedded `obj` at offset 0; `iommufd_lock_obj()` increments both `users` and `wait_cnt`; `iommufd_put_object()` decrements `users` before `wait_cnt` so destroy-wait logic never observes a false “busy” state; helpers distinguish plain destroy, tombstoning, and “put and try destroy” for auto-managed HWPTs.
- Dependencies: includes public `linux/iommufd.h`, UAPI `uapi/linux/iommufd.h`, xarray/maple/rwsem infrastructure, and internal `../iommu-priv.h`; declarations tie together `main.c`, `ioas.c`, `pages.c`, `viommu.c`, VFIO compatibility, test support, and access/event/fault subsystems.
- Integration role: this header is the glue layer that lets each implementation file share common structs and lifetime rules without exposing them as public kernel API.
- Configuration points: `CONFIG_IRQ_MSI_IOMMU` gates SW MSI install hooks; `CONFIG_IOMMUFD_TEST` exposes test-only entrypoints and fault injection helpers, otherwise stubs them to inert behavior.
- Risks: many invariants are encoded only by comments and inline helpers, especially object refcounting and lock ordering (`domains_rwsem -> iova_rwsem -> pages::mutex`); misuse across files would easily create UAFs or deadlocks.
- Study notes: read the comments around object removal and auto-domain lifetime carefully; they explain why some userspace-visible IDs behave differently from internal auto-managed objects.
