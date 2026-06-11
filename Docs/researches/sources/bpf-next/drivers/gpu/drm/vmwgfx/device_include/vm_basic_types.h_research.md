# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/vm_basic_types.h

Source group: `group-001824-4bd9a138e331`
Grouped report: `Docs/researches/groups/group-001824-4bd9a138e331_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/vm_basic_types.h`
Purpose: VMware-local basic type layer that bridges Linux kernel types/macros into the SVGA ABI headers and also defines MKS guest statistics structures.

Important symbols/configuration: fixed-width aliases (`uint32`, `int32`, `PPN64`, etc.), max-value macros, byte-shift helpers like `MBYTES_2_BYTES`, and the `MKSGuestStat*` family culminating in `MKSGuestStatInstanceDescriptor`.

Dependencies/integration: includes `<linux/kernel.h>`, `<linux/mm.h>`, and `<asm/page.h>`. Every SVGA protocol header here depends on these typedefs. The MKS stats types relate back to `CONFIG_DRM_VMWGFX_MKSSTATS`.

Risks/study notes: this is not a generic portability header; it is Linux-kernel specific despite VMware-style typedef names. The stats descriptor embeds user-level virtual addresses and pinned-page lists, so layout compatibility matters if host-side tools parse it directly.
