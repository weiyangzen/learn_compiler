# Research: sources/bpf-next/drivers/gpu/drm/vkms/Makefile

Source group: `group-001823-8adec86b0c35`
Grouped report: `Docs/researches/groups/group-001823-8adec86b0c35_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/Makefile`
- Purpose: object list for the VKMS driver.
- Important symbols/configuration: `vkms-y` aggregates core runtime pieces including driver, planes, output, formats, composer, config, configfs, colorops, LUTs, and writeback.
- Integration role: binds `CONFIG_DRM_VKMS` to `vkms.o` and routes `CONFIG_DRM_VKMS_KUNIT_TEST` into the `tests/` subdirectory.
- Study notes: the object list is a useful subsystem map; in this subset, `vkms_config*`, `vkms_composer*`, `vkms_formats*`, and `vkms_colorop.c` are central logic units.
