# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/Kconfig

Source group: `group-001824-4bd9a138e331`
Grouped report: `Docs/researches/groups/group-001824-4bd9a138e331_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/Kconfig`
Purpose: Kconfig entry for enabling the VMware virtual GPU DRM driver and an optional x86-only instrumentation knob.

Important symbols/configuration: `CONFIG_DRM_VMWGFX` is a `tristate`, depends on `DRM && PCI` and `(X86 && HYPERVISOR_GUEST) || ARM64`, selects `DRM_CLIENT_SELECTION`, `DRM_TTM`, `DRM_TTM_HELPER`, `MAPPING_DIRTY_HELPERS`, and temporarily `DRM_KMS_HELPER`. `CONFIG_DRM_VMWGFX_MKSSTATS` enables default `mksGuestStats` instrumentation and depends on `X86`.

Dependencies/integration: the temporary `DRM_KMS_HELPER` select is documented as transitional for legacy `drm_crtc_init` usage. The MKS stats option aligns with types in `vm_basic_types.h`.

Risks/study notes: the architecture gating is policy, not just hardware description; ARM64 is allowed without the `HYPERVISOR_GUEST` predicate. The comment about `DRM_KMS_HELPER` indicates ongoing refactor debt.
