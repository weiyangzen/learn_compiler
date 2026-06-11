# Research: sources/bpf-next/drivers/char/agp/amd-k7-agp.c

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/char/agp/amd-k7-agp.c`
- Purpose: AMD K7/Irongate/761/760MP AGP host-bridge driver.
- Important symbols: two-level GATT page structures (`struct amd_page_map`, `amd_irongate_private`), GATT allocation/free helpers, Irongate configure/cleanup/TLB flush, custom insert/remove routines, errata handling in `agp_amdk7_probe()`.
- Dependencies: PCI MMIO/config access, memory attribute changes (`set_memory_uc/wb`), AGP backend helpers.
- Integration role: implements chipset-specific aperture and GATT management, then registers with the common AGP backend.
- Risks: uses a manually managed two-level page directory/table scheme; probe contains chipset errata workarounds that modify bridge flags based on VGA vendor/revision; register MMIO mapping must succeed lazily in configure.
- Study notes: the notable behavior is explicit chipset errata mitigation, especially forced 1x / disabled SBA / fast writes on buggy revisions.
