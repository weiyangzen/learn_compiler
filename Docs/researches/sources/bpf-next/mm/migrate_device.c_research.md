# Research: sources/bpf-next/mm/migrate_device.c

Source group: `group-004010-00b5d8cef276`
Grouped report: `Docs/researches/groups/group-004010-00b5d8cef276_research.md`

## `sources/bpf-next/mm/migrate_device.c`
- **Purpose:** Driver-facing migration path for moving memory between system RAM and `ZONE_DEVICE` memory, especially device-private and device-coherent memory, using CPU page-table walks and migration PFN arrays.
- **Important symbols/configuration:** `migrate_vma_setup()`, `migrate_vma_pages()`, `migrate_vma_finalize()`, `migrate_device_range()`, `migrate_device_pfns()`, `migrate_device_pages()`, `migrate_device_finalize()`, `migrate_device_coherent_folio()`. Key THP-specific helpers: `migrate_vma_collect_huge_pmd()`, `migrate_vma_insert_huge_pmd_page()`, `migrate_vma_split_unmapped_folio()`. `CONFIG_ARCH_ENABLE_THP_MIGRATION` gates large-page support.
- **Dependencies:** Uses `mm_walk`, MMU notifiers, rmap removal, migration entries, `dev_pagemap` ownership checks, folio split helpers, memcg charging, anon rmap setup, and architecture PTE/PMD insertion helpers.
- **Integration role:** This file exposes the staged migration protocol drivers use: collect and unmap CPU mappings into `src[]`, let the driver allocate/copy into `dst[]`, migrate struct-page metadata, then restore CPU mappings. It also supports reverse migration from device PFNs back to normal memory without first resolving VMAs.
- **Notable behavior:** `migrate_vma_collect()` marks migratable entries and can treat holes in anonymous VMAs as allocatable destinations. `migrate_device_unmap()` isolates normal folios from LRU, installs migration entries, and rejects pinned pages via `migrate_vma_check_page()`. `__migrate_device_pages()` is the metadata move stage; it also supports filling previously empty anonymous CPU mappings with newly allocated device pages.
- **Risks:** Semantics are intentionally “best effort”: failure is signaled by clearing `MIGRATE_PFN_MIGRATE` bits, so callers must inspect arrays after each stage. Support is narrow for some paths: anonymous memory only for populate-on-hole/device-private insertion, and unsupported `ZONE_DEVICE` types are explicitly rejected. THP fallback/splitting introduces control-flow restarts and partial-compound cases that are easy to miss.
- **Study notes:** The clean mental model is `setup -> driver alloc/copy -> pages -> finalize`. Track `src[]`/`dst[]` bit flags (`MIGRATE_PFN_VALID`, `MIGRATE_PFN_MIGRATE`, `MIGRATE_PFN_COMPOUND`, `MIGRATE_PFN_WRITE`) closely; most control decisions are encoded there rather than via return codes.
