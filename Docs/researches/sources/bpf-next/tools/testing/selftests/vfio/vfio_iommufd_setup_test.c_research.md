# Research: sources/bpf-next/tools/testing/selftests/vfio/vfio_iommufd_setup_test.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/vfio_iommufd_setup_test.c`
Purpose: direct API test for VFIO character-device binding to iommufd and attaching/detaching IO address spaces. Important symbols: small raw ioctl wrappers for `VFIO_DEVICE_BIND_IOMMUFD`, `VFIO_DEVICE_GET_INFO`, `IOMMU_IOAS_ALLOC`, `VFIO_DEVICE_ATTACH_IOMMUFD_PT`, and detach; fixture opens both the cdev path and `/dev/iommu`. Integration role: isolates cdev+iommufd setup semantics from the larger `libvfio` stack. Risks/study notes: it tests failure modes explicitly, including repeated bind and invalid PT IDs; this is narrow API validation, not end-to-end DMA usage.
