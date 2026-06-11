# Research: sources/bpf-next/drivers/gpu/drm/vkms/Kconfig

Source group: `group-001823-8adec86b0c35`
Grouped report: `Docs/researches/groups/group-001823-8adec86b0c35_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/Kconfig`
- Purpose: build-time configuration for VKMS and its KUnit tests.
- Important configuration: `DRM_VKMS` depends on `DRM && MMU`, selects KMS helpers, shmem GEM helper, `CONFIGFS_FS`, and `CRC32`; `DRM_VKMS_KUNIT_TEST` depends on both `DRM_VKMS` and `KUNIT`.
- Integration role: enables the virtual DRM driver itself and optionally compiles its unit tests.
- Risks: the help text marks VKMS experimental; enabling KUnit tests is explicitly developer-focused and not distribution-oriented.
- Study notes: `CONFIGFS_FS` is selected because this subset includes a configfs-driven runtime configuration interface.
