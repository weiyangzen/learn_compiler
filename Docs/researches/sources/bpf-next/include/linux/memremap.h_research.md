# Research: sources/bpf-next/include/linux/memremap.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/memremap.h`
Defines the metadata and APIs for `ZONE_DEVICE` / remapped memory. Important structures are `vmem_altmap`, `enum memory_type`, `dev_pagemap_ops`, and `struct dev_pagemap`; helper inlines classify folios/pages as private/coherent/fsdax/p2pdma and expose per-folio `zone_device_data`.
Dependencies span MM zones, ranges, IO resources, percpu refs, and optional `CONFIG_ZONE_DEVICE`, `CONFIG_DEVICE_PRIVATE`, `CONFIG_PCI_P2PDMA`. Integration role is core infrastructure for DAX, HMM/device-private memory, CXL-like coherent memory, and PCI P2P DMA; risks are high because semantics differ radically by `memory_type`, reference management is explicit (`get_dev_pagemap`/`put_dev_pagemap`), and some callbacks are mandatory for private memory migration correctness.
