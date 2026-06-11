# Research: sources/bpf-next/tools/testing/selftests/iommu/iommufd_utils.h

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/iommu/iommufd_utils.h`
- Purpose: shared test utility layer wrapping IOMMUFD and selftest-specific ioctls with assert-style helpers and convenience macros.
- Important symbols: global buffers `buffer`, `mfd_buffer`, `BUFFER_SIZE`, `PAGE_SIZE`, `mfd`; mapping helpers `memfd_mmap()`, IOAS helpers `_test_ioctl_ioas_*`, mock-domain/HWPT/vIOMMU/PASID helpers, dirty-tracking helpers, `teardown_iommufd()`, and `EXPECT_ERRNO`.
- Dependencies/config: includes `kselftest_harness.h` plus `drivers/iommu/iommufd/iommufd_test.h`, so the header is tied to the in-tree selftest ABI and mock device protocol.
- Integration role: provides nearly all reusable test-side ABI shims used by `iommufd.c` and `iommufd_fail_nth.c`; it is effectively the userspace binding for the selftest-only IOMMUFD test driver.
- Risks: many helpers return raw `ioctl()` results rather than normalized `-errno`, so callers must know which convention applies. `_test_cmd_read_vevents()` computes `event = data + sizeof(*hdr)` inside a loop without indexing by `i`, so later entries appear to reuse the first payload. Header-level globals mean one translation unit gets its own state copy, which is intentional here but easy to misuse.
- Study notes: group helpers by protocol family: mock device/domain, IOAS map/unmap/file-map, access objects, dirty tracking, HWPT invalidation, VFIO-like fault queues, vIOMMU/vdevice/event queues, PASID operations.
