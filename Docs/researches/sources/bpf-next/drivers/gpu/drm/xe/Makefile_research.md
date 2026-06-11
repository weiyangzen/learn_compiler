# Research: sources/bpf-next/drivers/gpu/drm/xe/Makefile

Source group: `group-001829-f6df0f6732c6`
Grouped report: `Docs/researches/groups/group-001829-f6df0f6732c6_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/Makefile`
- Purpose: builds the xe driver, generated workaround sources, optional display/test/debug object sets, and header self-tests.
- Important symbols/configuration: `subdir-ccflags-*`, generator rules for `xe_wa_oob` and `xe_device_wa_oob`, the large `xe-y` object lists, conditional `xe-$(CONFIG_...)` additions, display shared-object rule from i915 sources, `obj-$(CONFIG_DRM_XE) += xe.o`, and `.hdrtest` generation.
- Dependencies/integration: ties Kconfig options to object inclusion, imports display code from i915 via compatibility headers, and ensures generated headers are prerequisites for all xe objects.
- Risks/study notes: generated-source rules are part of the ABI/build contract for workaround tables; display support reuses i915 source files directly, so config/include drift between trees is a likely maintenance hotspot. Header self-tests are only enabled with `CONFIG_DRM_XE_WERROR`.
