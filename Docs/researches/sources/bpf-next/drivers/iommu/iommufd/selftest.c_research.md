# Research: sources/bpf-next/drivers/iommu/iommufd/selftest.c

Source group: `group-002053-50bc7118f210`
Grouped report: `Docs/researches/groups/group-002053-50bc7118f210_research.md`

## `sources/bpf-next/drivers/iommu/iommufd/selftest.c`
- Purpose: kernel-side selftest implementation backing `IOMMU_TEST_CMD`, including a mock IOMMU bus/device/domain stack, selftest-only access files, fault injection, vIOMMU support, PASID tests, dirty tracking tests, and DMA-BUF revoke tests.
- Important symbols: `iommufd_test()` dispatches all selftest operations; `iommufd_test_syz_conv_iova_id()` and related helpers remap syzkaller-friendly pseudo-IOVAs to real areas; mock domain/device types (`mock_iommu_domain`, `mock_iommu_domain_nested`, `mock_dev`, `mock_viommu`, `mock_hw_queue`) emulate paging, nested, IOTLB, cache, IOPF, and vIOMMU behaviors; `selftest_access` wraps an `iommufd_access` behind an anon-inode FD for pin/unpin/rw testing.
- Dependencies: ties into core iommufd internals, Linux generic page-table mock helpers (`linux/generic_pt/iommu.h`), DMA-BUF, platform devices, debugfs fault injection, IOPF queue APIs, and mock bus/device registration.
- Integration role: validates core paths that are hard to drive through normal hardware, including attach/replace rollback, per-page refcount correctness, dirty logging, event delivery, nested invalidation, and internal access semantics.
- Configuration points: only built under `CONFIG_IOMMUFD_TEST`; global `iommufd_test_memory_limit` feeds temp allocation limits in `pages.c`; `fail_iommufd` debugfs attribute injects failures via `iommufd_should_fail()`.
- Risks: the file deliberately exercises rare error paths and unusual states; many helpers depend on exact object types and owner checks. The mock PASID replace code intentionally injects a failure on a specific sequence involving PASID 1024.
- Study notes: use `iommufd_test.h` alongside this file. Good entrypoints are `iommufd_test_mock_domain()`, `iommufd_test_create_access()`, `iommufd_test_dirty()`, and the DMA-BUF revoke helpers, because they each illuminate a different subsystem.
