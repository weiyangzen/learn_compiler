# Research: sources/bpf-next/drivers/accel/ivpu/Kconfig

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/Kconfig`
- Purpose: build-time configuration for the Intel NPU DRM accelerator driver.
- Important symbols/configuration: `DRM_ACCEL_IVPU` depends on `DRM_ACCEL`, `X86_64`, `PCI`, `PCI_MSI`; selects `FW_LOADER`, `DRM_GEM_SHMEM_HELPER`, `GENERIC_ALLOCATOR`, `WANT_DEV_COREDUMP`. `DRM_ACCEL_IVPU_DEBUG` enables stronger debug behavior and unsafe module params.
- Dependencies/integration: drives whether `intel_vpu` is built and whether debug-only code paths/module params are compiled.
- Risks/study notes: debug mode explicitly exposes unsafe knobs; help text constrains intended hardware generations but enforcement is elsewhere.
