# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/Makefile

Source group: `group-001373-00f96d5ec406`
Grouped report: `Docs/researches/groups/group-001373-00f96d5ec406_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/Makefile`
Purpose: object list and conditional build rules for the `amdgpu_dm` display-manager portion of DAL.

Important symbols/configuration:
- Built only when `CONFIG_DRM_AMD_DC` is non-empty.
- Base objects include `amdgpu_dm.o`, plane/crtc/irq/helpers/services/color/PSR/replay/quirks/wb/colorop/ISM and others.
- `dc_fpu.o` is added only under `CONFIG_DRM_AMD_DC_FP`.
- `amdgpu_dm_hdcp.o` is always included in this visible list; debugfs objects are conditional on `CONFIG_DEBUG_FS`.
- Adds `-I$(FULL_AMD_DISPLAY_PATH)/dc` and appends full paths into `AMD_DISPLAY_FILES`.

Dependencies:
- Tied directly to Kconfig toggles from `display/Kconfig`.
- Relies on `AMDDALPATH`, `FULL_AMD_DISPLAY_PATH`, and `AMD_DISPLAY_FILES` from upper Makefiles.

Integration role:
- Defines the concrete compilation unit set for the AMDGPU display manager layer within the larger display build.

Risks:
- Feature-specific source inclusion is split across Kconfig and Makefile, so auditing compiled behavior requires checking both.
- `ifneq ($(CONFIG_DRM_AMD_DC),)` means this subtree disappears entirely when DC is off.

Study notes:
- Use this as the source inventory for `amdgpu_dm`; it is the fastest way to see which implementation files participate under different configs.
