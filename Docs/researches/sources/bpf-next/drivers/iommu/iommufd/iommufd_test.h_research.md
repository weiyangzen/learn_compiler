# Research: sources/bpf-next/drivers/iommu/iommufd/iommufd_test.h

Source group: `group-002053-50bc7118f210`
Grouped report: `Docs/researches/groups/group-002053-50bc7118f210_research.md`

## `sources/bpf-next/drivers/iommu/iommufd/iommufd_test.h`
- Purpose: UAPI/selftest header defining the test ioctl command set, mock-device constants, and mock payload structures used by `CONFIG_IOMMUFD_TEST`.
- Important symbols: `struct iommu_test_cmd` is the multiplexed ioctl payload for `IOMMU_TEST_CMD`; `IOMMU_TEST_OP_*` enumerates operations for reserved ranges, mock domains, access objects, dirty tracking, IOPF/vIOMMU events, PASID attach flows, and DMA-BUF tests.
- ABI details: the union inside `struct iommu_test_cmd` contains per-operation input/output payloads; `last` is the trailing field used as the minimum-size marker in ioctl dispatch; several constants deliberately use sentinel values like `0xdeadbeef`/`0xfeedbeef` to identify selftest-only hardware info, viommu types, invalidation payload types, and defaults.
- Dependencies: includes `linux/iommufd.h` and base Linux integer types; shapes the ABI consumed by `selftest.c` and by selftests in user space.
- Integration role: provides a controlled, mock ABI surface for exercising internal behaviors that normal iommufd UAPI would not expose directly, including cache invalidation, nested-domain state, mock queues, and dmabuf revoke flows.
- Risks: this is test ABI, but still structured like UAPI; field layout, enum numbering, and sentinel constants matter to userspace tests and fuzzers.
- Study notes: useful map for understanding what the selftest implementation is meant to cover; the PASID, dirty, and vIOMMU structs show which advanced flows the repository considers part of the test matrix.
