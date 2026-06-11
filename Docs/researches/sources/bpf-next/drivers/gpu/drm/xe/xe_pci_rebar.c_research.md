# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pci_rebar.c

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pci_rebar.c`
- Purpose: resizes the LMEM BAR via PCI Resizable BAR support, optionally to a forced module-param size.
- Important symbols: `xe_pci_rebar_resize()`, `resize_bar()`, `LMEM_BAR`, `xe_modparam.force_vram_bar_size`.
- Dependencies/integration: called from PCI probe after early info init; uses PCI core helpers to query supported sizes, disable memory decoding temporarily, resize, and reassign bus resources.
- Risks/study notes: only runs when module param is nonnegative. It depends on a suitable large root-bus resource above 4G; otherwise logs BIOS/platform limitations. Failure is nonfatal and informational.
