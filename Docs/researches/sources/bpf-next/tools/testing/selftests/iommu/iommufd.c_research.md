# Research: sources/bpf-next/tools/testing/selftests/iommu/iommufd.c

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/iommu/iommufd.c`
- Purpose: main `iommufd` selftest suite for `/dev/iommu`, exercising object lifecycle, IOAS mapping/unmapping, HW pagetable allocation, nested paging, dirty tracking, VFIO compatibility, vIOMMU/vdevice paths, PASID attach/replace/detach, and access/pinning behavior.
- Important symbols: global setup via constructor `setup_sizes()`, fixtures `iommufd`, `change_process`, `iommufd_ioas`, `iommufd_mock_domain`, `iommufd_dirty_tracking`, `vfio_compat_mock_domain`, `iommufd_viommu`, `iommufd_device_pasid`; helpers `drop_cap_ipc_lock()`, `get_vm_pinned()`, `check_access_rw()`, `check_vfio_info_cap_chain()`.
- Dependencies/config: relies heavily on `iommufd_utils.h` wrappers, `linux/vfio.h`, kselftest harness macros, `/dev/iommu`, `/proc/*/status`, memfd mappings, huge pages (`MAP_HUGETLB`), `eventfd`, `fork`, and selftest-only ioctl opcodes from `iommufd_test.h`.
- Integration role: acts as ABI coverage for many user/kernel interfaces in the IOMMUFD subsystem, including VFIO-compat ioctls and selftest-only mock-device plumbing used to simulate devices, faults, invalidations, vIOMMU queues/events, and PASID-aware attachments.
- Risks: broad reliance on environment privileges and kernel config; many tests require root, hugepage support, or selftest mock facilities. `get_proc_status_value()` mixes `fgets()` with `fscanf(fp, ...)` on the same stream and may parse the wrong line, so accounting assertions are fragile. Many tests intentionally depend on kernel-side state transitions and exact errno behavior.
- Study notes: read by feature cluster, not linearly: command ABI validation first (`cmd_*`, `global_options`), then IOAS mapping/copy/range logic, then access pin/RW paths, then mock-domain/HWPT/nested invalidation, then dirty tracking, VFIO compat, vIOMMU, and PASID flows.
