# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pci.c

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pci.c`
- Purpose: central PCI probe/remove/PM glue and the static catalog of supported platforms, IP versions, engine masks, and feature flags.
- Important symbols: large `xe_device_desc` tables, graphics/media IP descriptor arrays, `pciidlist`, `read_gmdid()`, `handle_gmdid()`, `xe_info_init_early()`, `xe_info_init()`, `xe_pci_probe()`, suspend/runtime PM callbacks.
- Dependencies/integration: ties PCI IDs, GMD_ID MMIO, configfs feature gating, GT/tile allocation, display bring-up, PM init, REBAR resizing, SR-IOV hooks, survivability mode, and module params (`force_probe`).
- Risks/study notes: initialization is split into early static-desc setup and later GMDID-driven setup; VF GMDID reads bootstrap a temporary GT/GuC path very early. Probe ordering is deliberate: early MMIO/device probe must succeed before GT/tile allocation. Feature mismatches here propagate everywhere, including PAT choice and engine exposure.
