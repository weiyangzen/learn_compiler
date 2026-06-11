# Research: sources/bpf-next/drivers/pci/p2pdma.c

Source group: `group-002958-781c097560c8`
Grouped report: `Docs/researches/groups/group-002958-781c097560c8_research.md`

## `sources/bpf-next/drivers/pci/p2pdma.c`
- Purpose: PCI peer-to-peer DMA infrastructure. It initializes per-device P2PDMA state, exposes published provider memory through sysfs and mmap, adds BAR-backed P2P memory as `ZONE_DEVICE` pages, allocates/frees P2P memory, computes provider/client compatibility and distance, and helps choose providers.
- Important symbols/config: `struct pci_p2pdma` holds a gen_pool, published-state flag, cached map types, and per-BAR providers; compatibility is classified as `PCI_P2PDMA_MAP_BUS_ADDR`, `...THRU_HOST_BRIDGE`, or `...NOT_SUPPORTED`; host-bridge whitelist and ACS redirect checks drive routing policy.
- Dependencies/integration/risk: depends on genalloc, dev_pagemap, sysfs bin attributes, RCU, percpu refs, PCI topology helpers, and architecture quirks (`cpu_supports_p2pdma()`). Risks include complex lifetime rules around mmap’ed pages/pool teardown, cached compatibility invalidation, and conservative whitelist-based rejection when paths cross host bridges.
