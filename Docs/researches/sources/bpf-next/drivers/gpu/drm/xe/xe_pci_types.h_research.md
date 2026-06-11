# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pci_types.h

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pci_types.h`
- Purpose: type definitions for platform/device/IP description tables consumed during probe.
- Important symbols: `struct xe_device_desc`, `struct xe_graphics_desc`, `struct xe_media_desc`, `struct xe_ip`, `struct xe_subplatform_desc`.
- Dependencies/integration: powers the static descriptor tables in `xe_pci.c`; fields mirror many `xe->info` capabilities and GT allocation properties.
- Risks/study notes: many bitfields are packed flags; incorrect population affects engine visibility, PM behavior, address-space size, SR-IOV support, and downstream feature selection.
