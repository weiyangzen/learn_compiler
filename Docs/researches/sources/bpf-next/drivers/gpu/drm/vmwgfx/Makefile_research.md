# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/Makefile

Source group: `group-001824-4bd9a138e331`
Grouped report: `Docs/researches/groups/group-001824-4bd9a138e331_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/Makefile`
Purpose: defines the vmwgfx module object composition.

Important symbols/configuration: `vmwgfx-y := ...` lists the full object set linked into `vmwgfx.o`, including execution, TTM/BO, modesetting, command buffer, resource, shader, validation, dirty tracking, and `vmwgfx_vkms.o`. `obj-$(CONFIG_DRM_VMWGFX) := vmwgfx.o` ties it to the Kconfig symbol.

Dependencies/integration: this is the build manifest for the whole driver and shows that the device-include headers in this work item support a large multi-file implementation. Presence of `vmwgfx_vkms.o` suggests an internal virtual KMS path distinct from the standalone `vkms` driver.

Risks/study notes: object ordering can matter for initcall/link-time symbol resolution only in limited cases, but this list is still useful for subsystem mapping. It is a good starting point for locating the code that consumes the SVGA ABI headers.
