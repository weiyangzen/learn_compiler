# Research: sources/bpf-next/drivers/accel/ethosu/Kconfig

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/ethosu/Kconfig`
- Purpose: build-time enablement for the Arm Ethos-U DRM accelerator driver.
- Key symbols/config: `CONFIG_DRM_ACCEL_ARM_ETHOSU`, dependencies on `DRM_ACCEL`, ARM/ARM64 or `COMPILE_TEST`, and selects `DRM_GEM_DMA_HELPER`, `DRM_SCHED`, `GENERIC_ALLOCATOR`.
- Dependencies/integration: turns on the `ethosu.o` aggregation in the matching Makefile.
- Risks/study notes: no PCI/IOMMU assumptions here; this is a platform-device NPU driver.
