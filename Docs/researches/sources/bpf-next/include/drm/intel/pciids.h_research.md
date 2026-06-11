# Research: sources/bpf-next/include/drm/intel/pciids.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/intel/pciids.h`
Massive macro catalog of Intel PCI device IDs grouped by platform/GT, with kernel-only helpers like `INTEL_PCI_DEVICE` and `INTEL_VGA_DEVICE` to build match tables. It has almost no code dependency beyond PCI macros, and its integration role is device discovery/probe matching; the main risk is manual maintenance of a huge externally visible ID inventory, where typos, missing IDs, or grouping mistakes silently affect driver binding.
